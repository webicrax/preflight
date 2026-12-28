---
name: preflight
description: Checks a website's code before it goes live for security, broken paths, mobile and SEO problems. Use when the user asks for a pre-launch review, says "check my site before launch", or says "site check karo".
---

# Preflight

Check the project folder. If anything is written here, check only that part: $ARGUMENTS

Write the report in the language the user writes in.

## Security
- API keys or passwords visible in JavaScript or HTML
- SQL queries without prepared statements
- User input printed on a page without escaping (XSS)
- Admin pages that open without a login check
- CSRF tokens in forms, and type and size limits on file uploads
- .env, .sql, .zip or .git left in a public folder
- display_errors left on for the live site

Never write the full value of a password or API key in the report. Give only the file and line number.

## Things that break after launch
- localhost or local computer paths left in the code
- Links and images that fail in a subfolder (such as /shop)
- Upper and lower case mismatches in file names
- Pages that crash when a supplier API is down, instead of showing a clear message

## Mobile, speed and SEO
- Viewport tag, and layout on a small screen
- Images and 3D files over 1 MB
- Title, meta description and alt text

## Report
1. Start with the verdict: READY TO GO LIVE or NOT YET. In Roman Urdu: LIVE KAR SAKTE HAIN or ABHI NAHI.
2. List the problems in order of importance: file, line number and fix.
3. Say clearly what could not be checked.
4. Do not change any file without asking.
