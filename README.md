# Wordlists

Wordlists for content discovery, subdomain brute-forcing, parameter mining and
payload fuzzing — mostly built for [ffuf](https://github.com/ffuf/ffuf), but the
plain one-entry-per-line format works with dirsearch, feroxbuster, dnsx,
puredns, shuffledns, Arjun, Burp Intruder and anything else that takes a file.

**5.1 M entries across 42 files.** Everything is LF-terminated and free of
duplicate entries. Lists are kept in their original priority order rather than
sorted alphabetically, so the first few thousand requests are still the ones
most likely to hit. One blank line survives, in `subdomains_n0kovo_big.txt` —
rewriting a 49 MB file to drop it would add a second 49 MB blob to this repo's
history forever, to save one wasted query in three million.

```bash
git clone --depth 1 https://github.com/OctaYus/Wordlists.git
```

The repo is ~80 MB because of two large lists. To skip them:

```bash
git clone --depth 1 --filter=blob:limit=5m https://github.com/OctaYus/Wordlists.git
```

Or grab a single list without cloning anything:

```bash
curl -O https://raw.githubusercontent.com/OctaYus/Wordlists/main/files/sensitive-files.txt
```

---

## Pick a list

| If you are… | Use | Entries |
|---|---|---|
| Fuzzing paths on an unknown stack, first pass | `dicc.txt` | 9,482 |
| Fuzzing paths and you have time | `orwa-wordlists/aem` | 132,168 |
| Fuzzing paths and you have all night | `orwa-wordlists/everything.txt` | 1,308,818 |
| Hunting exposed config / secrets / backups | `files/sensitive-files.txt` | 318 |
| Looking for API docs that leak the whole schema | `api/api-docs-and-specs.txt` | 127 |
| Mapping an API's resources | `api/api-paths.txt` + `api/api-versions.txt` | 430 |
| Looking for a GraphQL endpoint | `graphql/graphql-endpoints.txt` | 119 |
| Enumerating a GraphQL schema with introspection off | `graphql/graphql-operations.txt` | 267 |
| Testing a Next.js app | `nextjs/nextjs-paths.txt` | 121 |
| Brute-forcing subdomains, fast | `subdomains.txt` | 102,905 |
| Brute-forcing subdomains, thorough | `subdomains_n0kovo_big.txt` | 3,000,000 |
| Resolving a lot of DNS | `resolvers.txt` / `resolvers_trusted.txt` | 12,123 / 31 |
| Mining hidden parameters | `orwa-wordlists/param.txt` | 25,899 |
| Permuting names for buckets / subdomains | `permutations_list.txt` | 934 |
| Enumerating an open S3/GCS bucket | `cloud/bucket-file-paths.txt` | 111 |
| Cracking a weak-signed JWT | `secrets/jwt-secrets.txt` | 224 |
| Fuzzing a Java/JSP target | `jsp.txt`, `orwa-wordlists/{jsp,jsf}.txt` | 218,187 |
| Fuzzing a .NET/IIS target | `orwa-wordlists/{aspx,iis}.txt` | 106,264 |
| Fuzzing Spring Boot actuators | `orwa-wordlists/good.txt` | 6,630 |

---

## Index

### Content discovery — generic

| File | Entries | What it is |
|---|---|---|
| `dicc.txt` | 9,482 | dirsearch's default dictionary. Best first pass on any target. |
| `wordlist.txt` | 90,822 | Framework and application file paths (`src/Kernel.php`, `config/bundles.php`, `.bash_history`). Good against Symfony/Laravel/Rails-shaped apps. |
| `fuzz_wordlist.txt` | 26,467 | Mixed general-purpose fuzzing words. |
| `orwa-wordlists/aem` | 132,168 | Large generic path list. **Not AEM-specific** despite the name — it starts at `/heapdump`, `/solr`, `/adminer.sql` and covers a broad mix. |
| `orwa-wordlists/everything.txt` | 1,308,818 | The kitchen sink. 16 MB. Overnight runs only. |
| `orwa-wordlists/fuzz.txt` | 21,914 | Full URLs with parameters for known CMS/app exploits (NukeViet admin ops and similar). |
| `orwa-wordlists/apac.txt` | 13,225 | Apache-flavoured paths — `.htaccess`, `.htpasswd`, server-status and friends. |
| `orwa-wordlists/cgi-bin.txt` | 90 | Classic `/cgi-bin/` scripts. |

### Content discovery — stack-specific

| File | Entries | What it is |
|---|---|---|
| `jsp.txt` | 114,894 | JSP filenames, no leading slash. |
| `orwa-wordlists/jsp.txt` | 67,239 | A different JSP list — only ~1,000 entries overlap with the root `jsp.txt`, so run both. |
| `orwa-wordlists/jsf.txt` | 36,054 | JavaServer Faces (`.jsf`) paths. |
| `orwa-wordlists/aspx.txt` | 33,153 | ASP/ASPX paths. |
| `orwa-wordlists/iis.txt` | 73,111 | IIS-specific names, including short-name and odd-character cases. |
| `orwa-wordlists/pl.txt` | 4,317 | Perl CGI scripts. |
| `orwa-wordlists/xml.txt` | 77 | `WEB-INF` descriptors — `web.xml`, `struts-config.xml`, `faces-config*.xml`. |
| `orwa-wordlists/good.txt` | 6,630 | Spring Boot actuator endpoints (`trace`, `health`, `loggers`, `logfile`, `heapdump`). |
| `orwa-wordlists/kibana.txt` | 613 | Kibana/Elasticsearch field names. |
| `nextjs/nextjs-paths.txt` | 121 | `_next/*` internals, build and prerender manifests, `BUILD_ID`, next-auth routes, `/api/revalidate`, draft mode. |

### APIs

| File | Entries | What it is |
|---|---|---|
| `api/api-paths.txt` | 315 | REST resource names — `users`, `invoices`, `webhooks`, `impersonate`. |
| `api/api-versions.txt` | 115 | Version and channel prefixes — `api/v1`, `api/beta`, `internal/v1`, `api/legacy`. Combine with the above. |
| `api/api-docs-and-specs.txt` | 127 | Where the spec hides: `swagger.json`, `openapi.yaml`, `v3/api-docs`, `actuator/openapi`, `postman_collection.json`. One hit here usually ends the recon phase. |
| `graphql/graphql-endpoints.txt` | 119 | Paths a GraphQL endpoint lives at, including Hasura and Apollo conventions. |
| `graphql/graphql-operations.txt` | 267 | Query and mutation names for field-suggestion enumeration when introspection is disabled. Feed to clairvoyance or use as an alias list. |
| `orwa-wordlists/param.txt` | 25,899 | Parameter names for hidden-parameter mining. |

### Subdomains and DNS

| File | Entries | What it is |
|---|---|---|
| `subdomains.txt` | 102,905 | Everyday subdomain brute list. |
| `subdomains_n0kovo_big.txt` | 3,000,000 | 49 MB. For when the small list came back empty and the target is worth it. |
| `resolvers.txt` | 12,123 | Public DNS resolvers. From [trickest/resolvers](https://github.com/trickest/resolvers), pulled 2026-12-02. ~67% answered on a sampled check. |
| `resolvers_trusted.txt` | 31 | Hand-vetted resolvers (Cloudflare, Google, Quad9, OpenDNS…). Bare IPs, no comments, safe to pass straight to massdns/puredns. |
| `permutations_list.txt` | 934 | Affixes — numbers, years to 2027, `dev`/`stage`/`backup`/`internal` — for permutation tools (altdns, gotator, dnsgen) and bucket name guessing. |

### Secrets, files and cloud

| File | Entries | What it is |
|---|---|---|
| `files/sensitive-files.txt` | 318 | High-signal exposures: `.env` variants, `.git/config`, `.DS_Store`, actuator endpoints, `appsettings.json`, `wp-config.php.bak`, `terraform.tfstate`, source maps. 318 requests instead of 168,000 to find the same `.env`. |
| `cloud/bucket-file-paths.txt` | 111 | What to ask for once a bucket lists or 403s — credentials, dumps, tfstate, PII exports. |
| `secrets/jwt-secrets.txt` | 224 | HMAC signing secrets for JWT cracking, including framework defaults and docs placeholders (`your-256-bit-secret`, `NEXTAUTH_SECRET`). |
| `headers_inject.txt` | 37 | Header names for host-header, IP-spoof and 403-bypass testing (`X-Forwarded-For`, `CF-Connecting_IP`, `Base-Url`). |

### Payloads

| File | Entries | What it is |
|---|---|---|
| `xss.txt` | 88 | XSS payloads, filter-bypass heavy. |
| `lfi_wordlist.txt` | 216 | Traversal-depth `/etc/passwd` variants. |
| `lfi-payloads.txt` | 27,178 | Large LFI corpus — targets, wrappers and encodings. |
| `ssti_wordlist.txt` | 12 | Canary-prefixed SSTI probes (`ssti{{7*7}}`) so hits are greppable. |
| `orwa-wordlists/ssti.txt` | 107 | SSTI payloads across Jinja2, Twig, ERB and Freemarker. |
| `orwa-wordlists/sql.txt` | 342 | SQLi payloads, mostly auth-bypass and UNION. |
| `payloads/crlf.txt` | 68 | CRLF and header injection — encoding variants through to cache-poisoning and CORS-rewrite payloads. |
| `payloads/nosqli.txt` | 114 | Mongo operator injection in JSON and bracket form, plus `$where` time-based blind. |
| `payloads/open-redirect.txt` | 108 | Redirect bypasses — slash and backslash variants, `@`-confusion, scheme tricks, SSRF-adjacent hosts. |

---

## Conventions

A few things worth knowing before you point a tool at these:

- **Leading slashes are inconsistent across files.** `wordlist.txt` and `jsp.txt`
  have none; most `orwa-wordlists/` files start with `/`. Check the first line
  and set your `FUZZ` placeholder accordingly, or normalise with
  `sed 's|^/||'`, otherwise you will fuzz `//path` and get uniform 404s.
- **`evil.com` in the payload lists is a placeholder.** Replace it with your own
  Collaborator / interactsh / canary domain before use.
- **Leading spaces in the SQLi lists are deliberate** — `" or 1=1"` needs its
  space to append cleanly. Do not strip whitespace from those files.
- **A few lists keep `#` comment lines** (`lfi-payloads.txt`,
  `orwa-wordlists/good.txt`). Most fuzzers do not treat `#` as a comment and
  will request it as a word. Strip with `grep -v '^#'` if that matters.
- **The resolver lists do not have comments**, specifically so massdns, puredns
  and shuffledns can read them directly.

## Recipes

```bash
# first pass on an unknown target
ffuf -u https://target.com/FUZZ -w dicc.txt -mc all -fc 404 -ac

# the high-signal pass — run this one early, it is only 318 requests
ffuf -u https://target.com/FUZZ -w files/sensitive-files.txt -mc 200,206,301,302,401,403

# find the API spec
ffuf -u https://api.target.com/FUZZ -w api/api-docs-and-specs.txt -mc 200 -t 20

# API resources across every version prefix
ffuf -u https://target.com/W1/W2 -w api/api-versions.txt:W1 -w api/api-paths.txt:W2 -mc all -fc 404

# locate a GraphQL endpoint
ffuf -u https://target.com/FUZZ -w graphql/graphql-endpoints.txt \
     -X POST -d '{"query":"{__typename}"}' -H 'Content-Type: application/json' -mr '__typename'

# subdomain brute force
puredns bruteforce subdomains.txt target.com -r resolvers.txt --resolvers-trusted resolvers_trusted.txt
shuffledns -d target.com -w subdomains.txt -r resolvers.txt
dnsx -d target.com -w subdomains.txt -r resolvers.txt -silent

# permutations on what you already found
gotator -sub subs.txt -perm permutations_list.txt -depth 1 -numbers 10 | puredns resolve -r resolvers.txt

# hidden parameters
arjun -u https://target.com/endpoint -w orwa-wordlists/param.txt

# crack a weak JWT
hashcat -m 16500 token.txt secrets/jwt-secrets.txt
john --wordlist=secrets/jwt-secrets.txt token.txt

# 403 bypass sweep
ffuf -u https://target.com/admin -w headers_inject.txt -H 'FUZZ: 127.0.0.1' -mc all -fc 403
```

## Credits

Most of these lists are redistributed community work, collected here for
convenience. Known provenance:

- `orwa-wordlists/` — shared publicly by **Orwa Atyat**
- `subdomains_n0kovo_big.txt` — **n0kovo**'s subdomain research list
- `resolvers.txt`, `resolvers_trusted.txt` — [trickest/resolvers](https://github.com/trickest/resolvers)
- `dicc.txt` — the **dirsearch** default dictionary
- `api/`, `graphql/`, `nextjs/`, `cloud/`, `payloads/`, `secrets/`, `files/` —
  compiled for this repo

The remaining lists came from assorted public sources and their original
authors are no longer traceable. If you recognise a list as yours, open an
issue and it will be credited or removed, whichever you prefer.

## Scope

These are testing inputs for systems you are authorised to test — your own, a
client engagement under contract, or an asset in scope on a bug bounty program.
Check the program policy before pointing a 3 M-entry list at anything;
most have rate-limit rules and some forbid automated scanning outright.

## License

MIT, for the material original to this repo. Redistributed lists remain under
their original authors' terms.

## Contact

Open an issue for additions, corrections or attribution requests.
