# A7s Analytics

## A7s Analytics Module

Add the following code to your module list in the `config/_default/module.toml` file.

```toml
[[imports]]
path = "github.com/gethugothemes/hugo-modules/seo-tools/a7s-analytics"
```

<hr>

## A7s Analytics Implementation

Call it, as a partial in your theme head.

```html
<!-- a7s analytics -->
{{ partial "a7s-analytics.html" . }}
```

Add the following configuration to your `config/_default/params.toml` file.

```toml
# A7s Analytics: see https://a7s.ai/docs/script and https://a7s.ai/docs/privacy-options
[a7s]
enable = false
site_key = ""             # your A7s.ai site key
# url_privacy = "standard" # "standard" (default), "strict", or "" to omit data-url-privacy
# cookieless = false       # set true to add data-cookieless (no browser storage)
# script_url = "https://a7s.ai/js/a7s-privacy.js" # override for a first-party proxy or classic script (https://a7s.ai/js/a7s.js)
# api = ""                 # optional first-party proxy event endpoint (sets data-api)
# outbound_links = false   # set true to add data-outbound-links
# file_downloads = false   # set true to add data-file-downloads
# scroll_depth = false     # set true to add data-scroll-depth
# hash_routing = false     # set true to add data-hash-routing
# form_submissions = false # set true to add data-form-submissions
```
