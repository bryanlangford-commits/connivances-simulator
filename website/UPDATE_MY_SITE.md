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

## Game site: connivances.com (LIVE)

File: `website\connivances\index.html` (and the `img` folder beside it).

Same loop, different bucket and distribution:

```powershell
aws s3 sync "C:\Work\claude code\Connivances_Visual_Studios\website\connivances" s3://connivances.com --delete --cache-control "public,max-age=300"
```

```powershell
aws cloudfront create-invalidation --distribution-id E2AZVCUXHXEUSZ --paths "/*"
```

Then wait about a minute and hard-refresh https://connivances.com with Ctrl+F5.

### The playable prototype at /play/

The "Play the prototype" buttons point at `/play/index.html`, which is a
published copy of the simulator. It is two files inside the site folder:
`website\connivances\play\index.html` (the self-contained sim) and
`website\connivances\play\cards.js` (the card data). Because they live inside
`website\connivances`, the normal deploy sync above publishes them and keeps
them safe from `--delete`.

To refresh the prototype after the sim changes, recopy both files from the
`simulator` folder and re-run the two commands above:

```powershell
Copy-Item "C:\Work\claude code\Connivances_Visual_Studios\simulator\index.html" "C:\Work\claude code\Connivances_Visual_Studios\website\connivances\play\index.html" -Force
Copy-Item "C:\Work\claude code\Connivances_Visual_Studios\simulator\cards.js" "C:\Work\claude code\Connivances_Visual_Studios\website\connivances\play\cards.js" -Force
```

(`simulator\index.html` is the self-contained "EMBED" build with the art baked
in; it only needs `cards.js` beside it. Hosting the directory alone would not
work because the S3 origin does not auto-serve `index.html` for a subfolder,
which is why the buttons point straight at the file.)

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
