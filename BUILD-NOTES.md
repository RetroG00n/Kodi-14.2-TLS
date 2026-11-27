# Kodi 14.2 "Modern SSL" — .deb build recipe (built 2026-11-24)

## The problem
Kodi 14.2 on iOS carries its HTTPS in `/Applications/Kodi.app/Frameworks/libcurl.4.dylib`:
**curl 7.21.6 + OpenSSL 0.9.8r (2011)**. OpenSSL 0.9.8 has no TLS 1.2, so every modern
HTTPS URL dies with `CCurlFile::FillBuffer - Failed: SSL connect error(35)`.
(A certificate problem would give error 60, not 35.)

## The fix
Replace that single file with a **libcurl 7.88.1 + OpenSSL 1.1.1w** built for
armv7 / iOS 5.1.1, then repackage the official 14.2 .deb (version bumped to 14.2-ssl2).
Proven on a real iPad 1 on 2026-11-24: Kodi starts, DllLibCurl resolves everything,
Player.Open on https://members.easynews.com → **HTTP 401** (full handshake),
Google → 403. Before: error 35 every single time.

## Recipe (Theos toolchain: clang 11.1, patched SDK 9.3, target `-target armv7-apple-ios5.1.1`)
⚠️ Pitfalls that cost real time:
- `-arch armv7` alone is IGNORED by this clang (silent x86_64 build!). You must pass `-target armv7-apple-ios5.1.1`.
- The toolchain's `ar` calls `aarch64-apple-darwin14-ranlib` (missing) → symlink it to `ranlib` in the toolchain's bin directory.
- The SDK 9.3 libsystem_c `.tbd` does not export `_strncmp` (it exists on the device — the old libcurl imports it) → add `-Wl,-U,_strncmp` at link time.
- OpenSSL: `./Configure linux-armv4 no-shared no-asm no-tests no-dso no-afalgeng` (afalg is Linux-only and breaks against the iOS SDK).
- curl: `./configure --host=arm-apple-darwin --with-ssl=<openssl prefix> --with-zlib --without-librtmp --without-libssh2 --without-libidn2 --without-nghttp2 --without-libpsl --disable-ldap --disable-ldaps --disable-manual`, with `PKG_CONFIG=/bin/false`.

## The final dylib (manual link, no libtool)
Objects: `lib/.libs/libcurl_la-*.o` + `vauth/.libs/*.o` + `vtls/.libs/*.o` (the convenience
sub-libraries — skip them and the Curl_auth_*/Curl_ssl_* symbols go missing) + **`stub.o`**:
- `__isOSVersionAtLeast(maj,min,patch)` → compares against 5.1.1 (absent from iOS 5's libSystem;
  it is what guards `connectx`: __builtin_available(iOS 9) = false → plain `connect()`).
- `CRYPTO_set_id_callback` / `CRYPTO_set_locking_callback` → no-ops. **Critical**: Kodi's
  DllLoader resolves them from libcurl (OpenSSL lived inside it in 2015); if they are missing
  you get "Unable to resolve exports from dll libcurl.4.dylib" and CCurlFile dies completely.
  They were removed in OpenSSL 1.1 (internally thread-safe), hence the shims.
Link: `-dynamiclib -lssl -lcrypto -lz -framework CoreFoundation
-Wl,-install_name,/Users/Shared/jenkins/workspace/IOS-ATV2-Helix/tools/depends/xbmc-depends/iphoneos4.2_armv7-target/lib/libcurl.4.dylib
-Wl,-compatibility_version,7.0.0 -Wl,-current_version,7.0.0 -Wl,-U,_strncmp`
(install name + compatibility version = the EXACT identity of the original).
Signing: `ldid -S`. Pre-packaging checks: exports ⊇ Kodi.bin's undefined `_curl*` symbols
AND ⊇ the DllLoader list (xbmc/filesystem/DllLibCurl.h/.cpp, Helix branch); new undefined
symbols audited one by one (all old POSIX/pthread, except the two pitfalls above).

## Packaging
`dpkg-deb -R` on the official .deb → swap in the new dylib (501:501, 755) → set the control
Version to `14.2-ssl2` → `dpkg-deb -Zgzip --build` (gzip only — old iOS dpkg and xz don't mix well).
After installing: `chown -R mobile:mobile /Applications/Kodi.app`.

## Known limits
- The new curl has no RTMP (the old one did, via librtmp) — Kodi keeps its own separate librtmp for its own streams; the intended use (FTP / local / HTTPS) is unaffected.
- Certificate verification uses the CA bundle that ships with Kodi; if a site ever returns error 60, refresh Kodi's cacert.pem.
