# Alok Yadav — Portfolio

Static website (single `index.html`, no build step).

## GitHub par upload
1. github.com par naya repository banao (e.g. `portfolio`).
2. Is folder ki saari files upload karo (index.html, robots.txt, sitemap.xml, README.md).

## Vercel par host
1. vercel.com par GitHub se login karo.
2. "Add New → Project" par jaake apni repo import karo.
3. Framework Preset: **Other**. Build Command aur Output Directory khali chhodo.
4. Deploy dabao. Tumhara live link mil jaayega.

## Deploy ke baad zaroor karo
- `robots.txt` aur `sitemap.xml` mein `[YOUR-DOMAIN]` ki jagah apna asli domain likho.
- `index.html` mein sabhi `[PLACEHOLDER]` bharo (email, phone, WhatsApp, reviews, prices, projects).
- `https://wa.me/` ke baad apna number likho (country code ke saath, bina + ke), e.g. `https://wa.me/91XXXXXXXXXX`.
- Forms: `index.html` mein `var EP='[FORM ENDPOINT]'` ki jagah Formspree (ya apne API) ka URL daalo.
- `<head>` mein canonical link aur og:url apne domain ke saath add karo.

## AI Assistant
Ye section Claude ke andar chalta tha. Alag hosting par chalane ke liye ek backend (Vercel serverless function) aur API key chahiye. Tab tak ye ek "not connected" message dikhata hai.
