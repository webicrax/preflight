# claude-skills

Claude ke liye skills. Skill ek chhoti si file hoti hai jis mein kisi kaam ki poori hidayat likhi hoti hai, taake har dafa sab kuch dobara na batana pare.

*Skills for Claude, written in Roman Urdu. The first one, `site-check`, reviews a website before it goes live.*

## Skills

| Skill | Kaam |
| --- | --- |
| [site-check](site-check/SKILL.md) | Website ko live karne se pehle security, paths, mobile aur SEO ke liye check karta hai |

## site-check

Project ka code parh kar batata hai ke website live karne ke liye tayyar hai ya nahi.

### Kya check karta hai

**Security**
- JavaScript ya HTML mein nazar aane wali API keys aur passwords
- SQL queries jo prepared statements ke baghair hon
- XSS, yaani user ka input jo escape kiye baghair print ho
- Admin pages jo login ke baghair khul jayein
- Forms mein CSRF token, aur file upload ki limit
- Public folder mein pari `.env`, `.sql`, `.zip` ya `.git`
- Live site par on `display_errors`

**Live hone par tootne wali cheezein**
- Code mein reh gaye `localhost` ya computer ke path
- Subfolder mein na chalne wale links aur images
- File names mein bare aur chote huroof ka farq
- Supplier API band hone par page ka crash hona

**Mobile, speed aur SEO**
- Viewport tag aur chhoti screen ka layout
- 1 MB se bari images aur 3D files
- Title, meta description aur alt text

### Report mein kya milta hai

1. Seedha faisla: **LIVE KAR SAKTE HAIN** ya **ABHI NAHI**
2. Masle ahmiyat ke hisab se, file, line number aur fix ke saath
3. Woh cheezein jo check na ho sakin

Skill ko hidayat hai ke poochhe baghair koi file change na kare, aur report mein kisi password ya API key ki poori value na likhe.

## Install

### Claude Code

```bash
git clone https://github.com/webicrax/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/site-check ~/.claude/skills/
```

Windows par `site-check` folder ko copy kar ke apne user folder ke andar `.claude\skills` mein rakh dein.

### Claude app

`site-check` folder ki zip bana kar apni skills mein upload karein.

## Istemal

Claude Code mein project folder khol kar likhein:

```
/site-check
```

Sirf ek hissa check karna ho to:

```
/site-check admin
```

Claude app mein project ki files de kar likhein: **site check karo**

## Yaad rahe

Yeh skill code parh kar masle dhoondta hai, is liye kuch cheezein reh bhi sakti hain. Live karne se pehle login, forms aur payment khud bhi chala kar dekh lein.
