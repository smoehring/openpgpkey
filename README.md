# openpgpkey

OpenPGP public key of Sebastian Michael Möhring, served via Web Key Directory (WKD, advanced method) at <https://openpgpkey.moehring.online/>.

- Fingerprint: `F45A C6BA F078 937A FF6E  555F 0D02 301C 3FEB 9957`
- UID: `sebastian@moehring.online`
- Armored key: [publickey.asc](publickey.asc)

Lookup:

```sh
gpg --auto-key-locate clear,wkd --locate-keys sebastian@moehring.online
```

WKD file: `.well-known/openpgpkey/moehring.online/hu/5cndseni3c7rxczmbppqz78bn1wcr114`

Hosting: GitHub Pages with custom domain; DNS `CNAME openpgpkey.moehring.online -> smoehring.github.io`.
