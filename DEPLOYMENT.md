# Deployment

This repo is prepared for GitHub Pages. Cloudflare setup depends on the domain name and Cloudflare account, so those records still need to be created in the dashboard or through an authenticated API token.

## GitHub Pages

1. Push this repo to GitHub.
2. Open the repository settings.
3. Go to `Pages`.
4. Set `Build and deployment > Source` to `GitHub Actions`.
5. Run the `Deploy static site to GitHub Pages` workflow, or push to `main`.

The workflow uploads only `site/`, so local APKs, keystores, and reverse-engineering files are not deployed.

## Custom Domain With Cloudflare DNS

Recommended order:

1. In GitHub, add the custom domain in `Settings > Pages`.
2. In Cloudflare DNS, add records for the same domain.
3. Wait for DNS and certificate provisioning.
4. Enable `Enforce HTTPS` in GitHub Pages when available.

For an apex domain such as `example.com`, GitHub Pages supports these `A` records:

```text
Type  Name  Content
A     @     185.199.108.153
A     @     185.199.109.153
A     @     185.199.110.153
A     @     185.199.111.153
```

Optional IPv6 records:

```text
Type  Name  Content
AAAA  @     2606:50c0:8000::153
AAAA  @     2606:50c0:8001::153
AAAA  @     2606:50c0:8002::153
AAAA  @     2606:50c0:8003::153
```

For `www.example.com`, create:

```text
Type   Name  Content
CNAME  www   YOUR-USERNAME.github.io
```

Do not point the `www` CNAME to a repository path. Use only `YOUR-USERNAME.github.io`.

## Cloudflare Pages Alternative

If you want Cloudflare Pages instead of GitHub Pages:

1. In Cloudflare, go to `Workers & Pages`.
2. Create a Pages project connected to the GitHub repo.
3. Use `site` as the output directory and leave the build command empty.
4. Add the custom domain from the Cloudflare Pages project settings.

The `site/_headers` file is included for Cloudflare Pages security headers.

## References

- GitHub Pages custom domains: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- Cloudflare Pages custom domains: https://developers.cloudflare.com/pages/configuration/custom-domains/
