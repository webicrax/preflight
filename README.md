# preflight

A skill for Claude that checks a website before it goes live. It reads your project's code and tells you whether the website is ready to go live. The [skill file](preflight/SKILL.md) is written in Roman Urdu.

## What it checks

**Security**
- API keys and passwords visible in JavaScript or HTML
- SQL queries without prepared statements
- User input printed without escaping (XSS)
- Admin pages that open without a login
- CSRF tokens in forms, and type and size limits on file uploads
- `.env`, `.sql`, `.zip` or `.git` left in a public folder
- `display_errors` left on in production

**Things that break after launch**
- `localhost` or local computer paths left in the code
- Links and images that fail in a subfolder
- Upper and lower case mismatches in file names
- Pages that crash when a supplier API is down

**Mobile, speed and SEO**
- Viewport tag and small-screen layout
- Images and 3D files over 1 MB
- Title, meta description and alt text

## What the report contains

1. A clear verdict: **LIVE KAR SAKTE HAIN** (ready to go live) or **ABHI NAHI** (not yet)
2. Problems in order of importance, each with the file, line number and fix
3. Anything that could not be checked

The skill tells Claude not to change any file without asking, and never to write a full password or API key in the report.

## Install

### Claude Code

```bash
git clone https://github.com/webicrax/preflight.git
mkdir -p ~/.claude/skills
cp -r preflight/preflight ~/.claude/skills/
```

On Windows, copy the inner `preflight` folder (the one with `SKILL.md`) into `.claude\skills` inside your user folder.

### Claude app

Zip the inner `preflight` folder (the one with `SKILL.md`) and upload it to your skills.

## Usage

In Claude Code, open your project folder and type:

```
/preflight
```

To check only one part:

```
/preflight admin
```

In the Claude app, attach your project files and write: **site check karo**

## Note

This skill finds problems by reading code, so it can miss some. Test logins, forms and payments yourself before going live.
