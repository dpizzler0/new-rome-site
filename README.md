# New Rome Immigrant Services

Static mobile-first website for **New Rome Immigrant Services** (新罗马移民服务) in Alhambra, CA, hosted via GitHub Pages at [newromeimmigration.com](https://newromeimmigration.com).

## Features
- Defaults to **English (`EN`)** with toggle for **Mandarin Chinese (`中文`)** and **Bilingual (`双语`)**
- Office photos (`images/`) and pulled-back advisor portrait
- **Pay with Zelle** section with static QR code, one-tap copy button, and appointment/privacy reminder
- Working hours, advance-appointment & right-to-refuse policy, and clear California non-attorney disclosure
- Callback request form opening a pre-filled email to `newromeinc@gmail.com`
- Mobile-first layout with sticky Call / Directions / Callback action bar

## Hosting Setup (GitHub Pages + Porkbun)
1. In GitHub **Settings → General**, change repository visibility to **Public** (free GitHub Pages requires a public repo).
2. In GitHub **Settings → Pages**, set Source to **Deploy from a branch → `main` / `/ (root)`**. (`CNAME` is already configured for `newromeimmigration.com`.)
3. In Porkbun **DNS Records** for `newromeimmigration.com`, remove default parking records and add:
   - **4 `A` records** (Host blank): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - **1 `CNAME` record** (Host `www`): `dpizzler0.github.io`
4. After DNS verifies in GitHub Pages settings, enable **Enforce HTTPS**.
