# How to update my websites (the short version)

Keep this open when you push a change. The full technical runbook is in
`DEPLOY.md`; this page is just the day-to-day loop.

The whole update is three steps: **change the file, run two commands, refresh.**

---

## Portfolio: bryan-langford.com (LIVE)

File: `website\portfolio\index.html` (and the resume PDF in the same folder).

After the file is edited, open **PowerShell** and run these two, in order:

```powershell
aws s3 sync "C:\Work\claude code\Connivances_Visual_Studios\website\portfolio" s3://bryan-langford.com --delete --cache-control "public,max-age=300"
```

```powershell
aws cloudfront create-invalidation --distribution-id EUE5P893NAF3H --paths "/*"
```

Then wait about a minute (the invalidation says `Completed`) and hard-refresh
the site with **Ctrl+F5**. Done.

- First command = upload the changed files.
- Second command = tell the CDN to stop serving the old copy.
- You can paste these into any PowerShell window; the full path means it does
  not matter what folder you are in.

---

## Game site: connivances.com (NOT deployed yet)

When it goes live it gets its own two commands, same shape, different bucket
and distribution. See `DEPLOY.md` Part A to stand it up the first time.

---

## The easy way

Just tell Claude what to change ("swap this line," "fix this typo"). Claude
edits the file and hands you these exact two commands to paste. You never have
to remember them, and you can always ask "what are the deploy commands again?"

## If something looks wrong

- Change did not show up? You probably skipped the **second** command (the
  invalidation), or need a **Ctrl+F5** hard refresh.
- An error in red? Copy it to Claude. Most likely the PowerShell window was
  closed and reopened (that is fine, the commands above still work from a fresh
  window).
