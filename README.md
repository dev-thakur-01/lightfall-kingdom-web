# Lightfall Kingdom Website

Static website for **Lightfall Kingdom** (`com.bdb.lightfallkingdom`), ready to deploy to `https://lightfallkingdom.doyent.com`.

## Files
- `index.html` — Landing page
- `privacy.html` — Privacy Policy (Google Play & AdMob compliant; contact: `adoyent@gmail.com`)
- `styles.css` — Styling matching the game's twilight indigo & gold palette
- `app-ads.txt` — AdMob authorized seller file (`pub-5658454591893562`)
- `icon.png` — App icon (copy from `../Echoes/Assets/Art/Icon.png`)

## Hosting & AdMob Verification Checklist
1. Deploy all files to the root of **`https://lightfallkingdom.doyent.com`** (so `privacy.html` is at `/privacy.html` and `app-ads.txt` is at `/app-ads.txt`).
2. **Important for AdMob `app-ads.txt`:** Because `lightfallkingdom.doyent.com` is a subdomain, AdMob's crawler follows the IAB spec and looks on the **root domain**:
   - **`https://doyent.com/app-ads.txt`**
   - Upload the exact same `app-ads.txt` file there too (in addition to `https://lightfallkingdom.doyent.com/app-ads.txt`) so verification passes.
3. In **Google Play Console → Store listing → Contact details**:
   - Website: `https://lightfallkingdom.doyent.com`
   - Privacy Policy URL (under **App content → Privacy policy**): `https://lightfallkingdom.doyent.com/privacy.html`
4. Verify both URLs open cleanly in a browser (and `app-ads.txt` shows only `google.com, pub-5658454591893562, DIRECT, f08c47fec0942fa0`).
5. Wait 24+ hours after your app is published on Google Play, then re-check status in AdMob.
