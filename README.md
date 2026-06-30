# fortislabs-redirect

Redirect-only GitHub Pages site for **fortislabs.ai**. It forwards every visitor to
[yzhao062.github.io](https://yzhao062.github.io/).

Temporary by design: the `fortislabs.ai` domain is slated to move to the USC FORTIS Lab
later. Until then this repo gives the domain working HTTPS through GitHub Pages and
forwards it to the personal site. Namecheap's URL forwarding only answered on HTTP, which
broke for HTTPS-first browsers (and for any browser holding an HSTS record from when the
domain previously ran on Pages).

## Files

- `index.html` and `404.html`: a meta-refresh plus a JavaScript redirect, so the root and
  every other path both forward to the homepage.
- `CNAME`: binds the `fortislabs.ai` custom domain to this Pages site.

## DNS

`fortislabs.ai` points at the four GitHub Pages apex addresses (`185.199.108.153`,
`185.199.109.153`, `185.199.110.153`, `185.199.111.153`). Enforce HTTPS is enabled in
Settings &rarr; Pages once the certificate provisions.
