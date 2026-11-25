# Kodi 14.2 « SSL moderne » — recette du .deb (fait le 2026-11-24)

## Le problème
Kodi 14.2 iOS embarque son HTTPS dans `/Applications/Kodi.app/Frameworks/libcurl.4.dylib` :
**curl 7.21.6 + OpenSSL 0.9.8r (2011)**. OpenSSL 0.9.8 ne connaît pas TLS 1.2 →
toute URL HTTPS moderne meurt en `CCurlFile::FillBuffer - Failed: SSL connect error(35)`.
(Un problème de certificat donnerait l'erreur 60, pas 35.)

## Le correctif
Remplacer ce seul fichier par un **libcurl 7.88.1 + OpenSSL 1.1.1w** compilés pour
armv7 / iOS 5.1.1, puis repaqueter le .deb officiel 14.2 (version bumpée 14.2-ssl2).
Prouvé sur l'iPad de Jeremy le 2026-11-24 : Kodi démarre, DllLibCurl résout tout,
Player.Open sur https://members.easynews.com → **HTTP 401** (handshake complet),
Google → 403. Avant : erreur 35 systématique.

## Recette (chaîne Theos : clang 11.1, SDK 9.3 patché, cible `-target armv7-apple-ios5.1.1`)
⚠️ Pièges qui ont coûté du temps :
- `-arch armv7` seul est IGNORÉ par ce clang (build x86_64 silencieux !). Il faut `-target armv7-apple-ios5.1.1`.
- Le `ar` de la toolchain appelle `aarch64-apple-darwin14-ranlib` (absent) → symlink vers `ranlib` dans le bin de la toolchain.
- Le `.tbd` libsystem_c du SDK 9.3 n'exporte pas `_strncmp` (il existe sur l'appareil — l'ancien libcurl l'importe) → `-Wl,-U,_strncmp` au lien.
- OpenSSL : `./Configure linux-armv4 no-shared no-asm no-tests no-dso no-afalgeng` (afalg = Linux seulement, casse avec le SDK iOS).
- curl : `./configure --host=arm-apple-darwin --with-ssl=<prefixe openssl> --with-zlib --without-librtmp --without-libssh2 --without-libidn2 --without-nghttp2 --without-libpsl --disable-ldap --disable-ldaps --disable-manual`, `PKG_CONFIG=/bin/false`.

## Le dylib final (lien manuel, pas libtool)
Objets : `lib/.libs/libcurl_la-*.o` + `vauth/.libs/*.o` + `vtls/.libs/*.o` (les sous-librairies
de commodité, sinon symboles Curl_auth_*/Curl_ssl_* manquants) + **`stub.o`** :
- `__isOSVersionAtLeast(maj,min,patch)` → compare contre 5.1.1 (absent de libSystem iOS 5 ;
  c'est lui qui garde `connectx` : __builtin_available(iOS 9) = faux → connect() normal).
- `CRYPTO_set_id_callback` / `CRYPTO_set_locking_callback` → no-op. **Critique** : le DllLoader
  de Kodi les résout depuis libcurl (OpenSSL y vivait en 2015) ; absents = « Unable to resolve
  exports from dll libcurl.4.dylib » et CCurlFile meurt au complet. Retirés d'OpenSSL 1.1
  (thread-safe interne), d'où les shims.
Lien : `-dynamiclib -lssl -lcrypto -lz -framework CoreFoundation
-Wl,-install_name,/Users/Shared/jenkins/workspace/IOS-ATV2-Helix/tools/depends/xbmc-depends/iphoneos4.2_armv7-target/lib/libcurl.4.dylib
-Wl,-compatibility_version,7.0.0 -Wl,-current_version,7.0.0 -Wl,-U,_strncmp`
(install name + compat = identité EXACTE de l'original). Signature : `ldid -S` (dans /tmp — ldid
échoue dans ~/workspace). Vérifs avant emballage : exports ⊇ symboles indéfinis `_curl*` de Kodi.bin
ET ⊇ la liste DllLoader (xbmc/filesystem/DllLibCurl.h/.cpp, branche Helix) ; indéfinis nouveaux
audités un par un (tous POSIX/pthread anciens, sauf les deux pièges ci-dessus).

## Empaillage
`dpkg-deb -R` du .deb officiel → remplacer le dylib (501:501, 755) → control Version `14.2-ssl2`
→ `dpkg-deb -Zgzip --build` (gzip seulement : le vieux dpkg iOS et le xz, prudence).
Installation à distance : scp (le proxy `connect_proxy.py` a été patché pour les gros envois —
tampon de sortie + select writable), puis **dpkg détaché** (`nohup sh -c 'dpkg -i ... > log 2>&1' &`)
+ polling du statut : un dpkg de 143 Mo prend ~5 min sur l'A4 et une session SSH directe meurt
au timeout de 60 s du proxy. Après install : `chown -R mobile:mobile /Applications/Kodi.app`.
Lancement sans écran : `activator send org.xbmc.kodi-ios` ; JSON-RPC via tunnel `ssh -L 18080:127.0.0.1:8080`.

## Limites connues
- Le nouveau curl n'a pas RTMP (l'ancien oui, via librtmp) — Kodi garde son librtmp séparé pour ses propres flux ; usage de Jeremy (FTP/local/HTTPS) non touché.
- La vérification de certificat utilise le bundle CA que Kodi fournit ; si un jour un site donne l'erreur 60, rafraîchir le cacert.pem de Kodi.
