# ⚙️ codemagic.yaml — Full Algorithm Walkthrough

> This is the annotated version of `codemagic.yaml` at the repo root.
> Every line explained. Every decision justified by a real failure.

---

## The Full File (Annotated)

```yaml
# ─────────────────────────────────────────────────────────────────
# TOP LEVEL: workflow registry
# Each key under `workflows:` is one independent CI pipeline.
# We have one: ios-release
# ─────────────────────────────────────────────────────────────────
workflows:
  ios-release:

    # Human-readable name shown in Codemagic dashboard
    name: iOS Release (App Store + TestFlight)

    # Mac Mini M2 = fastest available Apple Silicon builder
    # Required for iOS builds (only macOS can build iOS)
    instance_type: mac_mini_m2

    # Kill the build if it runs longer than 60 minutes
    # Prevents runaway builds consuming all your trial minutes
    max_build_duration: 60

    # ── INTEGRATIONS ──────────────────────────────────────────────
    # Links this workflow to your App Store Connect API Key
    # "codemagic" is the EXACT name you gave the integration in:
    #   Team Settings → Integrations → App Store Connect
    # ⚠️ Case-sensitive. "Codemagic" ≠ "codemagic"
    integrations:
      app_store_connect: codemagic

    # ── ENVIRONMENT ───────────────────────────────────────────────
    environment:

      # ios_signing: The "find and use" block (NOT a create block)
      # Codemagic looks up the certificate and profile you created
      # in the UI and injects them into the build machine's keychain.
      #
      # distribution_type: app_store → uses App Store distribution cert
      # bundle_identifier: must EXACTLY match your Bundle ID in Apple Portal
      ios_signing:
        distribution_type: app_store
        bundle_identifier: app.zad.shop

      # Custom variables available to all scripts as $VAR
      vars:
        # Apple ID number of your app in App Store Connect
        # Used by the auto-increment build number script
        APP_STORE_APPLE_ID: "6775432914"

        # Path to Flutter app inside the monorepo
        # Our repo root is MarcketPlace/ but Flutter is in mobile_app/
        # All scripts use: cd "$FLUTTER_APP_DIR" before running
        FLUTTER_APP_DIR: mobile_app

      # Flutter channel: stable = production-ready releases
      flutter: stable

      # xcode: latest = always use newest Xcode on the build machine
      # Keeps us compatible with latest iOS SDK requirements
      xcode: latest

      # cocoapods: default = use whatever CocoaPods version is default
      cocoapods: default

    # ── TRIGGERING ────────────────────────────────────────────────
    # When to automatically start a build
    triggering:
      events:
        - push              # trigger on every git push

      branch_patterns:
        - pattern: main     # only trigger from the main branch
          include: true
          source: true      # source branch (not PR target)

    # ── SCRIPTS ───────────────────────────────────────────────────
    # The build algorithm. Steps run in order. Any failure stops the build.
    scripts:

      # ── STEP 1: Dependency Installation ──────────────────────
      # Fetches all Dart packages declared in pubspec.yaml
      # Must run first — nothing else works without dependencies
      - name: Get Flutter packages
        script: |
          cd "$FLUTTER_APP_DIR"
          flutter pub get

      # ── STEP 2: iOS Config Generation ─────────────────────────
      # This step is THE FIX for Error #2 (CocoaPods platform error)
      #
      # --config-only: generates Xcode project + Podfile WITHOUT building
      # --no-codesign: skips code signing at this stage
      #
      # WHY THIS MUST COME BEFORE POD INSTALL:
      # Flutter regenerates the Podfile with the correct iOS deployment
      # target (13.0+) based on your pubspec.yaml and plugin requirements.
      # Without this step, CocoaPods uses the stale Podfile with iOS 12.0,
      # which is too old for current Flutter plugins → build fails.
      - name: Generate iOS config files (no codesign)
        script: |
          cd "$FLUTTER_APP_DIR"
          flutter build ios --config-only --no-codesign

      # ── STEP 3: CocoaPods ─────────────────────────────────────
      # Installs native iOS dependencies defined in Podfile
      # Runs AFTER flutter build ios --config-only (critical ordering!)
      # Works in the ios/ subdirectory, not the Flutter root
      - name: Install CocoaPods dependencies
        script: |
          cd "$FLUTTER_APP_DIR/ios"
          pod install

      # ── STEP 4: Profile Injection ─────────────────────────────
      # Reads the provisioning profile that was placed in the keychain
      # by the ios_signing environment block, then injects it into the
      # Xcode project's build settings.
      #
      # This is the bridge between:
      #   ios_signing (environment) → Xcode build (script)
      #
      # Without this step, Xcode doesn't know which profile to use
      # and code signing fails.
      - name: Apply provisioning profile to Xcode project
        script: |
          cd "$FLUTTER_APP_DIR/ios"
          xcode-project use-profiles

      # ── STEP 5: Build Number Auto-Increment ────────────────────
      # THE FIX for Error #6 (duplicate build number)
      #
      # Apple App Store Connect rejects any build number that was
      # ever used before — even for rejected/deleted builds.
      #
      # Algorithm:
      #   1. Fetch latest build number in TestFlight (TF_NUM)
      #   2. Fetch latest build number in App Store (AS_NUM)
      #   3. Take the higher of the two (BUILD_NUM)
      #   4. Add 1 → this becomes the new build number
      #
      # "2>/dev/null || echo '0'" handles the case where no
      # builds exist yet (first-ever build = starts at 1)
      #
      # We check BOTH TestFlight AND App Store because a build
      # number used in TF can't be reused in App Store.
      - name: Set build number from App Store Connect
        script: |
          cd "$FLUTTER_APP_DIR/ios"
          TF_NUM=$(app-store-connect get-latest-testflight-build-number "$APP_STORE_APPLE_ID" 2>/dev/null || echo "0")
          AS_NUM=$(app-store-connect get-latest-app-store-build-number  "$APP_STORE_APPLE_ID" 2>/dev/null || echo "0")
          BUILD_NUM=$(( TF_NUM > AS_NUM ? TF_NUM : AS_NUM ))
          echo "TestFlight: $TF_NUM | AppStore: $AS_NUM | Using: $BUILD_NUM → $((BUILD_NUM + 1))"
          agvtool new-version -all $(($BUILD_NUM + 1))

      # ── STEP 6: Final Build ────────────────────────────────────
      # Compiles the Flutter app into a signed IPA file
      #
      # --release: production build (optimized, no debug tools)
      # --dart-define=ENV=prod: injects ENV variable into Dart code
      # --export-options-plist: Xcode uses this to know:
      #   - distribution method (app-store)
      #   - signing identity
      #   - provisioning profile
      #   Codemagic writes this file automatically based on ios_signing block
      - name: Flutter build IPA
        script: |
          cd "$FLUTTER_APP_DIR"
          flutter build ipa \
            --release \
            --dart-define=ENV=prod \
            --export-options-plist=/Users/builder/export_options.plist

    # ── ARTIFACTS ─────────────────────────────────────────────────
    # Files to save after the build completes (success or failure)
    # The IPA is the deliverable. The Xcode logs help debug failures.
    artifacts:
      - mobile_app/build/ios/ipa/*.ipa
      - /tmp/xcodebuild_logs/*.log

    # ── PUBLISHING ────────────────────────────────────────────────
    # What to do with the IPA after it's built
    publishing:
      app_store_connect:
        auth: integration         # use the "codemagic" integration defined above

        # Upload to TestFlight for internal testing first
        submit_to_testflight: true

        # Do NOT submit directly to App Store Review
        # We do that manually after testing on TestFlight
        submit_to_app_store: false
```

---

## The Algorithm as a Flowchart

```
START
  │
  ▼
[flutter pub get]
  Installs Dart dependencies
  │
  ▼
[flutter build ios --config-only --no-codesign]
  ┌─ Regenerates Podfile with correct iOS 13+ target
  └─ Generates Xcode project settings
  │
  ▼
[pod install]
  Installs iOS native dependencies
  MUST come after flutter build ios --config-only
  │
  ▼
[xcode-project use-profiles]
  Injects UI-managed provisioning profile into Xcode
  Bridge: ios_signing block → Xcode build settings
  │
  ▼
[auto-increment build number]
  max(TestFlight_num, AppStore_num) + 1
  Prevents: "attribute already used" rejection
  │
  ▼
[flutter build ipa --release]
  Compiles + signs the final IPA
  Uses: profile from step 4, build number from step 5
  │
  ▼
[Publish to TestFlight]  ← automatic via Codemagic
  │
  ▼
END — Wait 10-15 min for Apple processing
```

---

## Key Design Decisions

### Decision 1: UI-Managed vs Script-Managed Signing
**Chosen:** UI-managed (`ios_signing` block)

Why:
- Simpler — no private key handling in scripts
- Less error-prone — Codemagic manages the keychain
- Transparent — visible in UI, easy to verify exists

Trade-off: You must create assets in UI before first build.

### Decision 2: monorepo `FLUTTER_APP_DIR` variable
**All scripts use** `cd "$FLUTTER_APP_DIR"` before running.

Why: The Flutter app is in `mobile_app/`, not at the repo root.
Without this, every command fails with "pubspec.yaml not found".

### Decision 3: `submit_to_app_store: false`
**Submit to TestFlight only**, not directly to App Store Review.

Why:
- Test on real device first
- Catch issues before Apple sees them
- Manual submission gives control over timing and review notes

### Decision 4: `max_build_duration: 60`
Cap at 60 minutes.

Why: Prevents a hanging build from consuming all 500 trial minutes.
Normal builds take ~15-20 minutes. 60 gives plenty of buffer.

---

## What's NOT in the yaml (and why)

```yaml
# NOT present (removed after failures):
keychain initialize          # conflicts with ios_signing block
fetch-signing-files --create # creates new cert = conflicts with UI cert
keychain add-certificates    # no .p12 files when using UI-managed certs
--certificate-key-passphrase # doesn't exist on fetch-signing-files
beta_groups: [Internal...]   # removed — group may not exist in TestFlight
```
