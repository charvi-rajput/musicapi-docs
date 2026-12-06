# Music API Developer Documentation

[![docs](https://github.com/charvi-rajput/musicapi-docs/actions/workflows/docs.yml/badge.svg)](https://github.com/charvi-rajput/musicapi-docs/actions/workflows/docs.yml)

Developer documentation for a sample Music API, built with MkDocs and an OpenAPI specification. It is a self-directed portfolio project, so the API and its credentials are fictional.

**Live site:** [charvi-rajput.github.io/musicapi-docs](https://charvi-rajput.github.io/musicapi-docs/)

## What is in the docs

| Section | What it covers |
| --- | --- |
| Overview | What the API does and its key concepts |
| Authentication | HTTP Basic authentication, with a first request |
| Endpoints | Every request, parameter and response, with curl examples |
| Rate limits | Limits, response headers and how to retry after a `429` |
| Errors and status codes | Every error code and the JSON error format |
| API Explorer | The OpenAPI file in Swagger UI, so developers can try each endpoint |
| Quickstart | Create, read, download and delete a playlist in five steps |
| Changelog | Release notes, including a breaking change with migration steps |

## How the docs are built

- The API is described once, in `docs/musicapi.yaml`. The API Explorer page renders that file with Swagger UI, so the spec is the single source of truth.
- The written pages are Markdown in `docs/`, built into a static site with MkDocs.
- A GitHub Actions workflow runs on every pull request and every push to `main`:
  - **Pull request:** installs MkDocs and its plugins, then runs `mkdocs build --strict`. A broken link or a page missing from the build fails the check.
  - **Push to `main`:** runs the same strict build, then deploys the site to the `gh-pages` branch, which GitHub Pages serves.

## Writing decisions

- **Reader:** a developer who knows REST and JSON but not this API.
- **Order:** Quickstart and Authentication come first, so a developer can make a working call quickly.
- **Errors on one page:** every endpoint can return the same errors, so they live in one place and each endpoint links to it.
- **Breaking changes:** the changelog marks them, shows before and after, and gives migration steps.

## Run it locally

```bash
git clone https://github.com/charvi-rajput/musicapi-docs.git
cd musicapi-docs
pip install mkdocs mkdocs-swagger-ui-tag pymdown-extensions
mkdocs serve
```

Open `http://127.0.0.1:8000` in your browser. To run the same check as the workflow, use:

```bash
mkdocs build --strict
```

## Project structure

```text
.github/workflows/docs.yml   build and deploy workflow
docs/                        Markdown pages and the OpenAPI file
docs/musicapi.yaml           OpenAPI specification
mkdocs.yml                   site settings and navigation
```

## Related

- [Swagger-generated Music API documentation](https://charvi-rajput.github.io/musicapi/): the same API in Swagger UI alone
- [Portfolio](https://charvi-rajput.github.io/)