# openpgpkey

OpenPGP public key of Sebastian Michael MÃ¶hring, served via Web Key Directory (WKD, advanced method) at <https://openpgpkey.moehring.online/>.

- Fingerprint: `F45A C6BA F078 937A FF6E  555F 0D02 301C 3FEB 9957`
- UID: `sebastian@moehring.online`
- Armored key: [publickey.asc](public/publickey.asc)

Lookup:

```sh
gpg --auto-key-locate clear,wkd --locate-keys sebastian@moehring.online
```

WKD file: `public/.well-known/openpgpkey/moehring.online/hu/5cndseni3c7rxczmbppqz78bn1wcr114`

Hosting: Cloudflare Workers static assets (`wrangler.jsonc`, served from `public/`; deploy command `npx wrangler deploy`, no build command). `public/_headers` sets CORS and the content type required by WKD.
