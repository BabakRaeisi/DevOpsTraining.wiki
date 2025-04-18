
 
This guide explains how to configure a custom domain (e.g. `recipeapp.example.com`) for your AWS-hosted application using Amazon Route 53, AWS Certificate Manager (ACM), and Amazon CloudFront.

---

## Prerequisites

- You own a domain (e.g. from Namecheap, GoDaddy, etc.)
- Your domain is already using **Route 53** as its DNS provider (hosted zone created)
- Your app is deployed and available via **CloudFront** (from a CloudFormation stack or manually)

---

## Step 1 – Request an SSL Certificate in ACM (us-east-1)

1. Open AWS Certificate Manager (ACM)
2. Make sure you're in the **N. Virginia** region (`us-east-1`)
3. Click **Request a certificate** → **Public certificate**
4. Add your domain (e.g. `recipeapp.example.com` or `*.example.com`)
5. Choose **DNS validation**
6. Complete the request
7. In the validation step, ACM will give you a **CNAME record**
8. Go to Route 53 → your hosted zone → create that exact CNAME record
9. Wait until ACM status becomes **Issued** (can take a few minutes)

---

## Step 2 – Add a Subdomain to Route 53

1. Go to **Route 53 → Hosted Zones → [your domain]**
2. Click **Create Record**
3. Record type: **A – IPv4 address**
4. Choose **Alias** → Yes
5. Choose alias target: your CloudFront distribution domain (e.g. `d3xyz1234abc.cloudfront.net`)
6. Record name: your subdomain (e.g. `recipeapp`)

✅ Final record: `recipeapp.example.com → CloudFront`

---

## Step 3 – Update CloudFront to Use Custom Domain

1. Go to CloudFront → Distributions → Edit your distribution
2. Add **Alternate domain name (CNAME)**: e.g. `recipeapp.example.com`
3. Under **SSL certificate**, choose **Custom SSL certificate (example.com)**
4. Select the ACM certificate that was issued
5. Save changes

---

## Notes

- CloudFront requires that ACM certificate be in **us-east-1**, no matter where your app is hosted.
- DNS changes (Route 53) may take a few minutes to propagate.
- After setup, visiting `https://recipeapp.example.com` will load your CloudFront-hosted app securely.

---

## Optional – Automating via CloudFormation
If you want to automate this setup with CloudFormation, you can:

- Create the ACM certificate (manually or via script)
- Reference the certificate ARN inside your CloudFront distribution config
- Use `AWS::Route53::RecordSet` to create the subdomain pointing to CloudFront

> Important: DNS validation for ACM via CloudFormation requires pre-created CNAME or custom scripting (not trivial for full automation).

---