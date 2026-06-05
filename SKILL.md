---
name: ios-publish
description: Publish the Zad Flutter app to iOS App Store via Codemagic. Use when asked to build iOS, publish to TestFlight, fix Codemagic signing errors, trigger a build, check build status, or resubmit to Apple Review.
when_to_use: Triggered by phrases like "publish iOS", "Codemagic build", "signing error", "provisioning profile", "TestFlight", "resubmit Apple", "ios build failed", "code signing"
disable-model-invocation: false
allowed-tools: Read Bash WebFetch
argument-hint: "[step: setup|build|resubmit|status]"
---

# 🍎 iOS Publish Skill — Zad App via Codemagic

**App:** زاد (Zad Marketplace) — Flutter monorepo → `mobile_app/`
**Bundle ID:** `app.zad.shop`
**Target:** Apple App Store + TestFlight via Codemagic CI/CD

> ⚠️ Before running ANY build: verify both signing assets exist in Codemagic UI.
> Missing either = guaranteed failure. See [references/codemagic-lessons.md](references/codemagic-lessons.md).

---

## 📋 Pre-Flight Checklist (Run This First)

Before triggering a Codemagic build, verify ALL of these:

```
[ ] 1. Codemagic UI → Settings → Code signing identities
       → iOS certificates tab: "Zad Distribution" ✅ (green checkmark)
       → iOS provisioning profiles tab: "Zad App Store" ✅

[ ] 2. Team Settings → Integrations → App Store Connect
       → Integration named exactly "codemagic" ✅ (case-sensitive!)

[ ] 3. GitHub repo has latest code pushed to `main` branch

[ ] 4. pubspec.yaml version is bumped (e.g. 1.0.1+3 → 1.0.2+4)
       File: mobile_app/pubspec.yaml → version: X.Y.Z+N

[ ] 5. codemagic.yaml is at the repo ROOT (not inside mobile_app/)
```

If ANY box is unchecked → fix it before triggering. Every unchecked box = a failed build.

---

## 🚀 Triggering a Build

### Option A: Auto-trigger (Recommended)
```bash
# Push to main branch → Codemagic triggers automatically
git push origin main
```

### Option B: Manual trigger
1. Go to https://codemagic.io/apps
2. Select **MarcketPlace** app
3. Click **Start new build** → workflow: **iOS Release** → **Start build**

---

## 🔐 Code Signing — The Critical Part

**Rule #1:** The `ios_signing` block in `codemagic.yaml` does NOT create anything.
It only *looks up* what you already created manually in the Codemagic UI.

**Rule #2:** There are TWO separate things. Both must exist before any build:

| Asset | Where to create | Name used |
|-------|----------------|-----------|
| Distribution Certificate | Codemagic UI → iOS certificates → `+` | `Zad Distribution` |
| Provisioning Profile | Codemagic UI → iOS provisioning profiles → `+` | `Zad App Store` |

**If either is missing** → you get:
```
No matching profiles found for bundle identifier "app.zad.shop"
```

See full error catalog: [references/codemagic-lessons.md](references/codemagic-lessons.md)

---

## 📊 Build Steps (What Codemagic Runs)

The algorithm in `codemagic.yaml` follows this sequence:

```
1. flutter pub get
   └─ installs all Dart/Flutter dependencies

2. flutter build ios --config-only --no-codesign
   └─ generates Xcode project + Podfile with correct iOS platform version
   └─ FIX: this step prevents CocoaPods "minimum deployment target" error

3. pod install  (in mobile_app/ios/)
   └─ installs native iOS dependencies (CocoaPods)
   └─ MUST run AFTER step 2 — not before

4. xcode-project use-profiles
   └─ injects the provisioning profile into the Xcode project
   └─ reads from Codemagic's managed signing assets

5. Auto-increment build number
   └─ fetches latest from TestFlight AND App Store
   └─ uses max(TF, AS) + 1
   └─ FIX: prevents "attribute already used" duplicate build error

6. flutter build ipa --release
   └─ compiles final IPA with code signing applied
   └─ uses export_options.plist from Codemagic environment

7. Publish → App Store Connect → TestFlight (automatic)
```

For the full annotated `codemagic.yaml`: [references/codemagic-algorithm.md](references/codemagic-algorithm.md)

---

## ❌ Error Quick-Reference

| Error (first words) | Cause | Fix |
|--------------------|-------|-----|
| `No matching profiles found` | Profile missing from Codemagic UI | Create profile in UI first |
| `CocoaPods could not find compatible versions for pod "Flutter"` | pod install before flutter build | Move `flutter build ios --config-only` BEFORE `pod install` |
| `Cannot save Signing Certificates without certificate private key` | Mixed UI + script cert management | Use ONLY UI-managed certs, remove `fetch-signing-files` script |
| `unrecognized arguments: --certificate-key-passphrase` | Wrong flag on wrong command | Remove flag — it belongs to `certificates create`, not `fetch-signing-files` |
| `Did not find any certificates from specified locations` | Keychain init without certs | Never mix manual `keychain initialize` with `ios_signing` block |
| `attribute with a value that has already been used` | Duplicate build number | Auto-increment script handles this — check it's in yaml |

Full details: [references/codemagic-lessons.md](references/codemagic-lessons.md)

---

## 🔄 After Successful Build

1. Wait ~10-15 min for Apple automated checks on TestFlight
2. Open TestFlight on iPhone → install build → test all scenarios
3. Go to App Store Connect → https://appstoreconnect.apple.com/apps/6775432914
4. Assign the new build to the App Store version
5. Fill Review Notes (demo account credentials + screen recording link)
6. Submit for Review

For resubmit after rejection: [references/credentials.md](references/credentials.md) has demo account info.

---

## 📁 Reference Files

| File | Contents |
|------|---------|
| [references/codemagic-lessons.md](references/codemagic-lessons.md) | All failed builds — errors, root causes, exact fixes |
| [references/codemagic-algorithm.md](references/codemagic-algorithm.md) | Full annotated codemagic.yaml with explanation |
| [references/credentials.md](references/credentials.md) | All accounts, IDs, API keys, server info |
