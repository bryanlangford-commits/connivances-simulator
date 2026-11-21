# Deploy runbook: connivances.com

How to publish the Connivances landing page to the web on your AWS stack
(IAM + S3 + CloudFront + Route 53). Built as plain static files, so a deploy
is really just "copy files to S3, then clear the CDN cache."

**You run every command here.** I never touch AWS or enter your credentials.
Anything in `ANGLE_BRACKETS` is a value you fill in once and reuse.

- Site files live in `website/connivances/` (this repo).
- Entry point is `index.html`. Images are in `website/connivances/img/`.
- Target domain: `connivances.com` (you own it; the hosted zone is in Route 53).

---

## Part A: One-time setup (first deploy only)

> **ALREADY PROVISIONED and live.** The connivances.com stack exists and is
> serving. You do NOT need Part A. For updates, use Part C with these values:
> - Bucket: `s3://connivances.com`
> - CloudFront distribution ID: `E2AZVCUXHXEUSZ`
> - CloudFront domain: `d12cvmcygvrttj.cloudfront.net`
> - ACM cert ARN: `arn:aws:acm:us-east-1:966239516407:certificate/a72bb860-ea93-4806-b261-995a7937e70c`
>
> Part A below is kept only as a record of how the stack was built.

You do this block once. After it is done, every future update is just Part C.

### A0. Prerequisites (one time, on your machine)

1. Install the AWS CLI v2 (if not already): https://aws.amazon.com/cli/
2. Create an IAM user for deploys (not your root account) with a policy that
   allows S3 write to the site bucket and CloudFront invalidation. A simple
   starting policy (tighten the bucket name later):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow",
         "Action": ["s3:PutObject","s3:DeleteObject","s3:ListBucket","s3:GetObject"],
         "Resource": ["arn:aws:s3:::connivances.com","arn:aws:s3:::connivances.com/*"] },
       { "Effect": "Allow",
         "Action": ["cloudfront:CreateInvalidation","cloudfront:GetDistribution","cloudfront:ListDistributions"],
         "Resource": "*" }
     ]
   }
   ```
3. `aws configure` with that user's access key, default region (the bucket
   region, e.g. `us-east-1`). Confirm with `aws sts get-caller-identity`.

> Note: the ACM certificate in step A2 **must** be in `us-east-1` for
> CloudFront, even if your bucket is elsewhere. Simplest path: put everything
> in `us-east-1`.

### A1. Create the S3 bucket (private; CloudFront reads it, the public does not)

```powershell
aws s3 mb s3://connivances.com --region us-east-1
aws s3api put-public-access-block --bucket connivances.com --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

We keep the bucket fully private and let CloudFront reach it through an Origin
Access Control (OAC). That is the current recommended pattern (no public
bucket, no legacy website endpoint).

### A2. Request the TLS certificate (ACM, in us-east-1)

```powershell
aws acm request-certificate --domain-name connivances.com --subject-alternative-names www.connivances.com --validation-method DNS --region us-east-1
```

This prints a `CertificateArn`. To validate it, get the DNS CNAME records ACM
wants and add them in Route 53:

```powershell
aws acm describe-certificate --certificate-arn <CERT_ARN> --region us-east-1 --query "Certificate.DomainValidationOptions[].ResourceRecord"
```

Create each `CNAME` it lists in your `connivances.com` hosted zone (Route 53
console is easiest for this one step). Wait until:

```powershell
aws acm describe-certificate --certificate-arn <CERT_ARN> --region us-east-1 --query "Certificate.Status"
```

returns `"ISSUED"` (usually a few minutes).

### A3. Create the CloudFront Origin Access Control

```powershell
aws cloudfront create-origin-access-control --origin-access-control-config "Name=connivances-oac,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3"
```

Note the returned OAC `Id`.

### A4. Create the CloudFront distribution

Easiest reliably: create it in the CloudFront console with these settings, or
via a JSON config file with `aws cloudfront create-distribution --distribution-config file://dist.json`. Settings:

- **Origin**: the S3 bucket `connivances.com.s3.us-east-1.amazonaws.com`
  (the REST endpoint, not the website endpoint).
- **Origin access**: the OAC from A3.
- **Viewer protocol policy**: Redirect HTTP to HTTPS.
- **Default root object**: `index.html`
- **Alternate domain names (CNAMEs)**: `connivances.com`, `www.connivances.com`
- **Custom SSL certificate**: the ACM cert from A2.
- **Compress objects automatically**: Yes.
- (Optional) **Custom error response**: 403 and 404 return `/index.html` with
  200. Only needed once you add deep links; a single page does not require it.

After it is created, note the **Distribution ID** and the **domain name**
(`dxxxxxxxxxxxxx.cloudfront.net`).

### A5. Attach the bucket policy (let only this distribution read the bucket)

CloudFront shows the exact policy to paste when you add the OAC origin; it
looks like this (fill in your account id and distribution id):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::connivances.com/*",
    "Condition": { "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
    }}
  }]
}
```

```powershell
aws s3api put-bucket-policy --bucket connivances.com --policy file://bucket-policy.json
```

### A6. Point the domain at CloudFront (Route 53)

In the `connivances.com` hosted zone, create two **A records** as **Alias**
targets to the CloudFront distribution domain (`dxxxx.cloudfront.net`):

- `connivances.com` -> Alias -> CloudFront distribution
- `www.connivances.com` -> Alias -> CloudFront distribution

(Console: Create record, toggle Alias on, "Alias to CloudFront distribution,"
pick the distribution. Do the same for the `www` record.)

Done. The first upload in Part C makes the site live.

---

## Part B: Optimize images before the first upload (recommended, one time)

The faction emblems are ~500 KB PNGs rendered at 82 px, and the auspice tiles
are ~300 KB each. That is roughly 4.5 MB of art for a one-page site. Shrinking
it cuts load time and your (tiny) bandwidth bill. Two options:

- **Quick:** convert the emblems/auspice art to WebP at a sane size. If you
  have `cwebp` installed: `cwebp -q 80 fac_builder.png -o fac_builder.webp`
  (then update the `src=` in `index.html`).
- **Tell me to do it:** I can batch-convert and downsize the `img/` folder and
  rewrite the `index.html` references in one pass. Just say the word.

Not a blocker. The site works fine as-is; this is polish.

---

## Part C: Routine deploy (every time you update the site)

You have two ways to push an update. Use whichever you like.

**Option 1: keep doing what you already do.** Open the S3 bucket in the AWS
console and upload the contents of `website\connivances\` (the `index.html` and
the `img` folder). That still works. Its only downsides: it does not remove
files you deleted locally, and it does not refresh the CloudFront cache, so you
may need to wait or run the invalidation command below yourself.

**Option 2: the one-command sync (faster, handles deletes + cache).** The path
below is the full absolute path to the folder, so you can paste this into any
PowerShell window and it works no matter what folder you are in:

```powershell
aws s3 sync "C:\Work\claude code\Connivances_Visual_Studios\website\connivances" s3://connivances.com --delete --cache-control "public,max-age=300"
```

Then refresh the CloudFront cache so visitors see the new version right away
instead of waiting for the edge cache to expire:

```powershell
aws cloudfront create-invalidation --distribution-id E2AZVCUXHXEUSZ --paths "/*"
```

That is it. Changes are live within a minute or two.

> `--delete` removes files from S3 that no longer exist in your local folder,
> keeping the bucket an exact mirror of `website\connivances`. Drop that flag if
> you ever want to leave old files in place.

### Optional: longer cache for images, short cache for HTML

Images rarely change; HTML changes often. If you want browsers to cache the art
hard but always re-check the page, run two syncs instead of one:

```powershell
aws s3 sync "C:\Work\claude code\Connivances_Visual_Studios\website\connivances\img" s3://connivances.com/img --cache-control "public,max-age=604800"
aws s3 sync "C:\Work\claude code\Connivances_Visual_Studios\website\connivances" s3://connivances.com --exclude "img/*" --delete --cache-control "public,max-age=300"
```

---

## Verify

1. `https://connivances.com` loads over HTTPS (padlock, no warning).
2. `http://connivances.com` redirects to `https://`.
3. `www.connivances.com` works too.
4. Hard-refresh (Ctrl+F5) after an invalidation to confirm you see the new build.

---

## Cost sanity check

For a single low-traffic landing page this runs to a few cents to a dollar a
month: S3 storage of a few MB, CloudFront egress on light traffic, and the
Route 53 hosted zone (~$0.50/mo). The ACM certificate is free. No surprises.

---

# Deploy runbook: bryan-langford.com (portfolio)

Same stack, second bucket + distribution, fully independent of the game site.
The domain `bryan-langford.com` is registered and its Route 53 hosted zone was
created automatically at registration, so you can skip straight to the AWS
resources. Files live in `website/portfolio/`.

> **PROVISIONED 2026-11-21 and live.** The one-time setup (P1 through P4) is
> done. You only need Part P5 from here on. Key values:
> - Bucket: `s3://bryan-langford.com`
> - CloudFront distribution ID: `EUE5P893NAF3H`
> - CloudFront domain: `dxvk3db2rjr5q.cloudfront.net`
> - Hosted zone ID: `Z10076981TJGFHD98U1GY`
> - ACM cert ARN: `arn:aws:acm:us-east-1:966239516407:certificate/54c0cac5-b882-49d0-98af-9481f6dc6425`

### P1. Bucket (private)

```powershell
aws s3 mb s3://bryan-langford.com --region us-east-1
aws s3api put-public-access-block --bucket bryan-langford.com --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

### P2. Certificate (ACM, us-east-1)

```powershell
aws acm request-certificate --domain-name bryan-langford.com --subject-alternative-names www.bryan-langford.com --validation-method DNS --region us-east-1
```

Add the validation CNAMEs it prints into the `bryan-langford.com` hosted zone
(same as step A2), and wait for status `ISSUED`.

### P3. OAC + distribution + bucket policy

Repeat A3, A4, A5 with:
- OAC name `bryan-langford-oac`
- Origin `bryan-langford.com.s3.us-east-1.amazonaws.com`
- Alternate domain names `bryan-langford.com`, `www.bryan-langford.com`
- The ACM cert from P2
- Default root object `index.html`
- Bucket policy `Resource: arn:aws:s3:::bryan-langford.com/*` and the new
  distribution's `SourceArn`

### P4. Route 53 alias records

In the `bryan-langford.com` hosted zone, create two A-record aliases to the
new CloudFront distribution:
- `bryan-langford.com` -> Alias -> CloudFront distribution
- `www.bryan-langford.com` -> Alias -> CloudFront distribution

### P5. Routine deploy (portfolio)

Same two options as Part C (console upload, or the sync below). Full absolute
path, so it runs from any PowerShell window:

```powershell
aws s3 sync "C:\Work\claude code\Connivances_Visual_Studios\website\portfolio" s3://bryan-langford.com --delete --cache-control "public,max-age=300"
aws cloudfront create-invalidation --distribution-id EUE5P893NAF3H --paths "/*"
```

The portfolio folder holds `index.html` and the resume PDF. When you add a
headshot or other assets, drop them in `website\portfolio\img\` and the same
sync publishes them.

> Reminder: the portfolio still has a couple of open items (headshot, final
> email choice). Fill those in before the first real deploy, or deploy an
> intentional early version.
