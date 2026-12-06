# API Version History

This page lists every public release of the Music API, newest first.

## Versioning policy

The Music API follows [Semantic Versioning](https://semver.org). A version number has three parts: MAJOR.MINOR.PATCH.

| Part | It changes when | Example |
| --- | --- | --- |
| MAJOR | A change is not backward compatible. Existing code may break. | 1.1.0 to 2.0.0 |
| MINOR | A feature is added in a backward-compatible way. | 1.0.0 to 1.1.0 |
| PATCH | A bug is fixed in a backward-compatible way. | 1.1.0 to 1.1.1 |

> **Note:** The `version` field in the OpenAPI file (0.3.0) is the version of the specification document. It is separate from the API release numbers on this page.

---

## Version 2.0.0 - Rate limits, pagination limits and 404 responses

**Release date:** 2026-12-06  
**Status:** Stable  
**Version type:** Major release (contains a breaking change)

### Summary

Version 2.0.0 adds rate limits and pagination limits. It also changes the status code returned when a playlist does not exist. If your code handles the old `401` response to a `DELETE` request, update it before you upgrade.

### Breaking changes

`DELETE /playlist/{playlist-id}` now returns `404 Not Found`, instead of `401 Unauthorized`, when the playlist does not exist or is already deleted. A `401` now always means your credentials are missing or invalid.

| | Before 2.0.0 | From 2.0.0 |
| --- | --- | --- |
| Status code | `401 Unauthorized` | `404 Not Found` |
| Response body | `{ "errormsg": "This playlist is already deleted." }` | `{ "errormsg": "Playlist not found." }` |

**How to migrate**

1. Find code that treats a `401` response to a `DELETE` request as "already deleted".
2. Handle `404` for that case instead.
3. Treat `401` only as a problem with your credentials. See [Authentication](../api/authentication.md).

### New features

- **Rate limits.** Requests are now limited for each account. A request over the limit returns `429 Too Many Requests` with a `Retry-After` header, and responses include `X-RateLimit-*` headers. See [Rate limits](../api/rate-limits.md).
- **Pagination limits.** `limit` on `GET /playlist` defaults to 20 and has a maximum of 100. `offset` defaults to 0. See [Endpoints](../api/endpoints.md).
- **404 responses.** `GET /playlist/{playlist-id}` and `GET /playlist/{playlist-id}/image` return `404 Not Found` when the playlist does not exist.

### Known limitations

- No support for file uploads or media streaming yet.
- Webhooks and SDKs are not yet available.

---

## Version 1.1.0 - New Features Release

**Release date:** 2025-04-26  
**Status:** Stable  
**Version type:** Minor release

### Summary

Version 1.1.0 adds endpoints to fetch a single playlist and to fetch a playlist as an image.

### New features

- `GET /playlist/{playlist-id}`: fetch a playlist by ID.
- `GET /playlist/{playlist-id}/image`: fetch a playlist by ID as an image.

---

## Version 1.0.0 - Initial Public Release

**Release date:** 2025-03-15  
**Status:** Stable  
**Version type:** Major release

### Summary

Version 1.0.0 is the first official release of the Music API. It includes the core playlist features and HTTP Basic authentication.

### New features

- `POST /playlist`: create a new playlist.
- `GET /playlist`: fetch all playlists for the authenticated user.
- `DELETE /playlist/{playlist-id}`: delete a playlist by ID.
- **Authentication:** HTTP Basic, sent in the `Authorization` header.

### Technical details

- The base path is `/v3`.
- JSON is the default request and response format.
- All endpoints follow RESTful principles.
- Error responses use one format:

```json
{
  "errormsg": "This is an error message"
}
```

- This release has no rate limits.