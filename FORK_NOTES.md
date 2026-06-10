# Hexagone fork notes

This is **hexagone-studio's fork** of
[parse-community/Parse-SDK-iOS-OSX](https://github.com/parse-community/Parse-SDK-iOS-OSX),
consumed by [localekit-macos](https://github.com/hexagone-studio/localekit-macos)
via SwiftPM (branch `hexagone-patches`).

## Why this fork exists

Upstream `PFKeychainStore` stores the current user's **session token and auth
data** in the **legacy (login) keychain** on macOS. Legacy keychain items are
protected by an ACL bound to the *code signature of the app that wrote them*,
so whenever LocaleKit's signature changes — a rotated Developer ID
certificate, or switching between Debug and Release builds — macOS shows the
**"LocaleKit wants to access key … in your keychain" password prompt at every
launch** while Parse restores the session.

This fork adds `kSecUseDataProtectionKeychain` to the keychain query template
in `Parse/Parse/Internal/PFKeychainStore.m`
(`_keychainQueryTemplateForService:`). The data-protection keychain scopes
items to the **team / access-group entitlement** instead of the code
signature, which is stable across all builds signed by the same team — so the
prompt never appears. The flag is a no-op on iOS (always data-protection
there). This mirrors what LocaleKit's own `KeychainManager` and Firebase's
`GoogleUtilities` already do.

As of February 2026 there is **no upstream release or commit** containing this
fix (latest checked: 6.1.1; `PFKeychainStore.m` unchanged since 2018).

## ⚠️ If you update from upstream later

**Do not lose this patch.** If you rebase/merge a newer parse-community
release into this fork (or are tempted to switch back to the upstream
package):

1. Check whether upstream now sets `kSecUseDataProtectionKeychain` in
   `PFKeychainStore.m`. Quick check:
   `grep -rn kSecUseDataProtectionKeychain Parse/`
2. If it does **not**, re-apply the patch block in
   `_keychainQueryTemplateForService:` (marked `HEXAGONE FORK PATCH`) —
   otherwise the **keychain password prompt at launch comes back** for every
   LocaleKit user after the next certificate change.
3. Keep the patched branch `hexagone-patches` as the branch LocaleKit's
   `Package.resolved` points to.

## Branch layout

- `hexagone-patches` — upstream tag `6.1.1` + the keychain patch. This is the
  branch LocaleKit depends on.
- Everything else mirrors upstream.

## Side effect to remember

Items written to the legacy keychain by unpatched builds are invisible to
patched builds (different keychain). Users logged in with a pre-fork build
have to sign in once more. Decided acceptable on 2026-06-10 (app unreleased).
