# Using a Content Delivery Network (CDN)

A *Content Delivery Network* is a distributed network of servers that can deliver static content to users around the world.

## When to use a CDN?

**Large Media Files:** PhotoPrism stores photos and videos that can be very large. A CDN can help speed up the delivery of these files to users.

**Global Audience:** If your PhotoPrism instance is accessed from different locations around the world, a CDN can help reduce latency and improve the overall user experience by delivering content from servers that are closer to your users.

**Many Users:** If your PhotoPrism instance is getting a lot of traffic, a CDN can improve application performance by reducing the load on your server.

![Network Diagram](https://dl.photoprism.app/img/diagrams/content-delivery.svg?classes=w100)

## Config Options

You can use the following config options to specify the URL of an external CDN and change the cache expiration time for thumbnails and other static content:

| Environment                  | CLI Flag            | Default | Description                                                 |
|------------------------------|---------------------|---------|-------------------------------------------------------------|
| PHOTOPRISM_CDN_URL           | --cdn-url           |         | content delivery network `URL`                              |
| PHOTOPRISM_CDN_VIDEO         | --cdn-video         | false   | stream videos over the specified CDN                        |
| PHOTOPRISM_HTTP_CSP          | --http-csp          |         | HTTP Content-Security-Policy (CSP) `HEADER` *plus*          |
| PHOTOPRISM_HTTP_CACHE_PUBLIC | --http-cache-public | true    | allow static content to be cached by a CDN or caching proxy |
| PHOTOPRISM_HTTP_CACHE_MAXAGE | --http-cache-maxage | 2592000 | time in `SECONDS` until cached content expires              |
| PHOTOPRISM_HTTP_VIDEO_MAXAGE | --http-video-maxage | 21600   | time in `SECONDS` until cached videos expire                |

!!! info ""
    `PHOTOPRISM_HTTP_CACHE_PUBLIC` is enabled automatically as soon as a `PHOTOPRISM_CDN_URL` is
    configured, which is why it defaults to `true` here; without a CDN it defaults to `false`, as
    shown in the [config reference](config-options.md#web-server). Publicly cacheable content can be
    served by a CDN or caching proxy without accessing your instance if it is already cached.

!!! note ""
    Since a CDN cannot check whether a user is signed in, `PHOTOPRISM_PREVIEW_ACCESS` should be set to `"token"`, which is the default. Our [December 23, 2026 release](../release-notes.md#december-23-2026) does not start if a CDN is configured and the value is `"session"`.

## Cross-Origin Requests

Browsers only let a script read responses from another origin, i.e. another scheme, host, or port, if that server allows it with [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) headers. PhotoPrism adds the headers static assets need when they are served through a CDN. For the API, you can use the following config options, for example if you develop a web app on another origin that uses the PhotoPrism API:

| Environment             | CLI Flag       | Default                                                                       | Description                                                                                                              |
|-------------------------|----------------|-------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| PHOTOPRISM_CORS_ORIGIN  | --cors-origin  |                                                                               | origin `URL` allowed to make cross-origin requests (leave blank to disable, * to allow all)                              |
| PHOTOPRISM_CORS_HEADERS | --cors-headers | Accept, Range                                                                 | request `HEADERS` that cross-origin requests may send, e.g. Authorization, Content-Type and X-Auth-Token for API clients |
| PHOTOPRISM_CORS_EXPOSE  | --cors-expose  | Accept-Ranges, Content-Disposition, Content-Encoding, Content-Range, Location | response `HEADERS` that scripts on the allowed origin may read                                                           |
| PHOTOPRISM_CORS_METHODS | --cors-methods | GET, HEAD, OPTIONS                                                            | one or more `METHODS` that may be used when performing a cross-origin request                                            |

`PHOTOPRISM_CORS_ORIGIN` accepts the following values:

- **Empty (default):** no CORS headers are added to API responses, so only the web interface served by your instance can read them.
- **An origin**, e.g. `https://app.example.com`: scripts on this origin may send requests to the API and read the responses. Specify the scheme, the host and, if it is not the default, the port, without a path or a trailing slash, since browsers compare the value exactly.
- **`*`:** scripts on any website may send requests to the API and read the responses. Only use it if this is really what you want, e.g. in a test environment, and specify an origin otherwise.
- **`null`:** this is not a wildcard, but the origin browsers send for pages that do not have one of their own, such as local files, sandboxed frames, and `data:` URLs. Since any such page matches it, we recommend not using `null`.

CORS headers do not grant access by themselves: a script still needs valid credentials, e.g. an [access token](../developer-guide/api/auth.md) in a request header, which must also be allowed with `PHOTOPRISM_CORS_HEADERS`.

Browsers ask the server which request methods and headers are allowed before they send certain requests. `PHOTOPRISM_CORS_METHODS` and `PHOTOPRISM_CORS_HEADERS` are the answer to these preflight requests, while `PHOTOPRISM_CORS_EXPOSE` lists the response headers that scripts may read. The defaults are sufficient for reading public files. A web app that signs in and uses the API to browse and edit pictures needs additional values, for example:

```yaml
services:
  photoprism:
    environment:
      PHOTOPRISM_CORS_ORIGIN: "https://app.example.com"
      PHOTOPRISM_CORS_METHODS: "GET, HEAD, OPTIONS, POST, PUT, PATCH, DELETE"
      PHOTOPRISM_CORS_HEADERS: "Accept, Range, Authorization, Content-Type, X-Auth-Token"
      PHOTOPRISM_CORS_EXPOSE: "Accept-Ranges, Content-Disposition, Content-Encoding, Content-Range, Location, X-Count, X-Limit, X-Offset, X-Preview-Token, X-Download-Token"
```

This also applies to mobile apps whose interface is a web page with an origin of its own, e.g. `capacitor://localhost`. Native apps and the web interface of your instance do not need these options.

While `PHOTOPRISM_CORS_ORIGIN` is set, the sign-in endpoint `POST /api/v1/session` only accepts requests with `Content-Type: application/json`, so scripts must send this header, e.g. `curl -H 'Content-Type: application/json' -d '{"username": "...", "password": "..."}'`, and web apps that sign in from the allowed origin need `Content-Type` in `PHOTOPRISM_CORS_HEADERS`. The OAuth token endpoint keeps accepting form-encoded requests.

## CDN Providers

### bunny.net

![Bunny CDN](https://dl.photoprism.app/img/website/bunny-cdn.svg){ class='md right' }
If you don't have a CDN provider yet, we can recommend [bunny.net](https://link.photoprism.app/bunny-cdn). This EU-based company has a cute name, but is a reputable provider with [excellent performance](https://www.cdnperf.com/), a wide range of features, and more than 20,000 customers including big names like Hyundai. We also chose bunny.net for our website and public demo as they are fully compliant with the GDPR.[^1]

Pricing starts at $0.005/GB and there is no minimum usage or monthly fee, so you only pay for what you actually need.

[Learn more ›](https://link.photoprism.app/bunny-cdn)

### Cloudflare

[Cloudflare](https://www.cloudflare.com/) works similarly to a [reverse proxy](proxies/traefik.md) and allows you to make a private server publicly accessible over the Internet. This means that users accessing your instance through their service will only see a single URL as if they were connecting directly.

You must therefore **not configure a CDN URL** for your site, as this may prevent the user interface from loading. Also note that their free tier [does not include video streaming](https://www.cloudflare.com/plans/), so there may be problems with video playback if you are not a paying customer.

[^1]: We receive a $20 credit when you sign up through our link, which helps us fund the project infrastructure.
