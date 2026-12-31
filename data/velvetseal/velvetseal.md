## Details

VelvetSeal creates wax-sealed digital letters that stay locked until a chosen date and time zone, such as midnight on New Year. Free text letters are compressed into the `#v1=` URL fragment in browser memory, so the message stays out of server databases and HTTP logs. Each letter can also be exported locally as a printable A5 or 4x6 QR postcard PDF.

- Runs in browser memory under `CSP connect-src 'none'` with zero cookies
- 390px mobile layout places the wax-seal envelope stage above the fold
- Optional unlock passcode stored only as a truncated SHA-256 hash inside the fragment
- Up to 5 Polaroid photos can be previewed locally in browser RAM (not included in the free text fragment)
- Built-in procedural Web Audio ambience (`music-box`, `fireplace`, `rain-piano`)

## Pricing

Open as a Free Local Preview with no account required and zero ads (`checkoutEnabled: false`).

## Links

- Website: <https://seal.deepfundai.com/>
- Technical Guide: <https://gist.github.com/lsustc/739cc6120db8b5291a375dc1d70435e2>
