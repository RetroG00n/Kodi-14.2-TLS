# Kodi 14.2 with modern TLS — for iOS 5.1.1

Stock Kodi 14.2 Helix with **one file replaced**: `Frameworks/libcurl.4.dylib`, rebuilt as **libcurl 7.88.1 + OpenSSL 1.1.1w** for armv7 / iOS 5.1.1.

(14.2 is not the newest Kodi that runs on iOS 5 — 16.1 Jarvis does too — but it's much lighter on the iPad 1's 256 MB of RAM, and 16.1's HTTPS is just as dead on iOS 5.)

## Why

The libcurl inside the official 14.2 package is curl 7.21.6 with
**OpenSSL 0.9.8r (2011)** — it predates TLS 1.2 entirely, so every HTTPS
source fails with `SSL connect error (35)`. The handshake itself is
impossible; no setting can fix it.

The replacement dylib keeps the **same install name** and the **same
compatibility version (7.0.0)** as the original, and adds two tiny no-op
shims (`CRYPTO_set_id_callback`, `CRYPTO_set_locking_callback`) for
OpenSSL 1.0 symbols that Kodi's library loader still resolves from
libcurl. Everything else in the package is untouched stock Helix.

## Verified

On a real iPad 1 (iOS 5.1.1, jailbroken):

- Kodi starts clean, no "Unable to resolve exports" errors.
- HTTPS requests complete full TLS handshakes with modern servers and
  return real HTTP responses (previously: error 35, always).
- **Direct HTTPS video playback works end to end**: a 1.1 GB 720p MKV
  streamed straight from a modern HTTPS host, playback position
  advancing in real time, AC3 audio — no local relay, no workarounds.

## Install

Download the `.deb` from the Releases page and install it
(`dpkg -i`, Filza, or Cydia):

- Package: `org.xbmc.kodi-ios`, version **14.2-ssl2**
- Installs over an existing 14.2 — userdata and settings are kept.

## Caveats

- The new curl is built **without RTMP** (Kodi's own separate librtmp
  is untouched).
- TLS verification uses Kodi's bundled CA store; an exotic certificate
  chain could give error 60.
- Tested on iPad 1 / iOS 5.1.1 only.

## Build

The full recipe — toolchain flags, OpenSSL/curl configuration, the
shims, the audits — is in [BUILD-NOTES.md](BUILD-NOTES.md), so anyone
can reproduce the library build.

## License

Kodi is GPL open-source software; this project only swaps one library
inside the official package. curl and OpenSSL keep their own licenses.

*Made with a lot of patience and help from an AI assistant, because
this tablet refuses to die.*
