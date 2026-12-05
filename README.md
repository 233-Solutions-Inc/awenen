<p align="center">
  <a href="https://awenen.com"><img src="logo.svg" alt="Awenen" width="96"></a>
</p>

# Awenen

[Awenen](https://awenen.com) is bot and fraud detection for websites. It watches a site's
traffic, learns what normal looks like, links related visitors together, and tells you
which ones are not who they claim to be.

This repository is the public home of the **Awenen proxy**, the container you run in front
of your site. The full documentation is at [awenen.com/docs](https://awenen.com/docs).

## The proxy

```
ghcr.io/233-solutions-inc/awenen-proxy:0.5.0
```

The proxy sits between your visitors and your site. It forwards every request to your site
unchanged and reports each one to Awenen, which is what fills your dashboard.

- **It fails open.** If anything of Awenen's goes wrong, requests still reach your site.
- **It comes out quickly.** One change sends visitors straight to your site again.
- **It is small.** A quarter of a CPU and 512 MB suits most sites.

## Run it

You need a site key from your Awenen dashboard and the port your site listens on (`3000`
below).

```
docker run -d --name awenen-proxy --network my-site \
  -p 8080:8080 -p 127.0.0.1:8081:8081 \
  -e Awenen__Upstream=http://site:3000 \
  -e Awenen__Key="$AWENEN_KEY" \
  -e Awenen__IngestUrl=https://ingest.awenen.com/v1/events \
  --restart unless-stopped \
  ghcr.io/233-solutions-inc/awenen-proxy:0.5.0
```

Then send your visitors to port `8080` instead of your site. Port `8081` serves the proxy's
status page for your own checks; never make it public.

The [install guide](https://awenen.com/docs/proxy/install) has the steps for each place a
site runs:

- Azure Container Apps, as a sidecar in your app
- Kubernetes, as a sidecar in your pod
- Docker Compose
- Docker

## Documentation

- [Quickstart](https://awenen.com/docs/quickstart): from a new site to events on your dashboard
- [Install the proxy](https://awenen.com/docs/proxy/install)
- [Configuration](https://awenen.com/docs/proxy/configuration): every setting and its default
- [If the proxy fails](https://awenen.com/docs/proxy/reliability): probes, failover, and how to take the proxy out of the path
- [Troubleshooting](https://awenen.com/docs/proxy/troubleshooting): what to check when traffic or events go missing
- [Common questions](https://awenen.com/docs/proxy/faq): what a deploy does to the proxy, and how it updates

## Versions

Each release is a version tag, and a published version never changes. There is no `latest`
tag: pin the version you run, and move to a new one when you choose to.

## Help

Write to [support@awenen.com](mailto:support@awenen.com).

---

Awenen is a product of [233 Solutions Inc.](https://www.233solutions.ca)
© 2026 233 Solutions Inc. All rights reserved.
