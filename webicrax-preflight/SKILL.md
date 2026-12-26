---
name: webicrax-preflight
description: Website ko live karne se pehle security, paths, mobile aur SEO ke liye check karta hai. Use when the user says site check karo, live karne se pehle dekho, or asks for a pre-launch review.
---

# Webicrax Preflight

Project folder check karo. Agar yahan kuch likha ho to sirf wahi check karo: $ARGUMENTS

## Security
- API keys ya passwords jo JavaScript ya HTML mein nazar aa rahe hon
- SQL queries jo prepared statements ke baghair hon
- User ka input jo escape kiye baghair page par print ho (XSS)
- Admin pages jo login check ke baghair khul jayein
- Forms mein CSRF token, aur file upload par type aur size ki limit
- .env, .sql, .zip ya .git jo public folder mein pare hon
- display_errors jo live site par on ho

Report mein kisi password ya API key ki poori value kabhi na likho. Sirf file aur line number batao.

## Live hone par tootne wali cheezein
- localhost ya computer ke path jo code mein reh gaye hon
- Links aur images jo subfolder (jaise /koonj) mein na chalein
- File names mein bare aur chote huroof ka farq
- Supplier API band ho to page crash na ho, saaf message aaye

## Mobile, speed aur SEO
- Viewport tag, chhoti screen par layout
- 1 MB se bari images aur 3D files
- Title, meta description aur alt text

## Report
1. Pehle batao: LIVE KAR SAKTE HAIN ya ABHI NAHI.
2. Masle ahmiyat ke hisab se: file, line number, aur fix.
3. Jo check na ho saka, woh saaf likho.
4. Poochhe baghair koi file change na karo.
