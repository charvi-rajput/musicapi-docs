# API Endpoints

The following endpoints allow you to get, create and delete your playlists via the Music API.

**Base URL:** `https://api.muzicplayz.com/v3`

Every request needs HTTP Basic authentication over `https`. See [Authentication](authentication.md). In the examples, `-u YOUR_USERNAME:YOUR_PASSWORD` makes curl send the `Authorization: Basic ...` header for you. Run the examples in a Unix-style shell. In Windows PowerShell, use `curl.exe` instead of `curl`.

Any endpoint can return `401`, `404` or `429`. See [Errors & status codes](errors.md) and [Rate limits](rate-limits.md).

## Data objects

### Playlist object

| Element | Type | Description |
| --- | --- | --- |
| `id` | integer | ID of the playlist |
| `name` | string | Name of the playlist |
| `songs` | array | Songs in the playlist. See [Song object](#song-object). |

### Song object

| Element | Type | Description |
| --- | --- | --- |
| `id` | integer | ID of the song |
| `title` | string | Title of the song |
| `artist` | string | Name of the artist |

### Error object

| Element | Type | Description |
| --- | --- | --- |
| `errormsg` | string | A message that describes the error |
| `logdata` | object | Log details for the error. Not every error includes it. |
| `logdata.entry` | integer | The log entry number |
| `logdata.date` | integer | The date of the log entry |

-----

## Returns the playlists - GET Playlists

Gets all the playlists of a user.

### URL

```text
GET https://api.muzicplayz.com/v3/playlist
```

### Query parameters

| Parameter | Description | Type | Default | Required |
| --- | --- | --- | --- | :---: |
| `limit` | Maximum number of playlists to return. The maximum is 100. | integer | 20 | No |
| `offset` | Number of playlists to skip. Use it with `limit` to get the next page. | integer | 0 | No |
| `search` | Returns only playlists whose name contains this text. | string | None | No |

### Pagination

This endpoint returns playlists in pages. Use `limit` and `offset` to move through them.

To get a page, use this formula:

`offset = (page number - 1) x limit`

For the third page with 20 playlists per page, the offset is 40:

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist?limit=20&offset=40" \
  -H "Accept: application/json"
```

The response is an array with no total count. If it contains fewer playlists than your `limit`, or is an empty array, you have reached the last page.

### Sample request

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist?limit=10&offset=20&search=jazz" \
  -H "Accept: application/json"
```

### Response

`200 OK` returns an array of [Playlist objects](#playlist-object).

```json
[
  {
    "id": 12,
    "name": "Morning Jazz",
    "songs": [
      {
        "id": 301,
        "title": "Sample Song",
        "artist": "Sample Artist"
      }
    ]
  }
]
```

-----

## Creates a playlist - POST Playlist

Creates a playlist.

### URL

```text
POST https://api.muzicplayz.com/v3/playlist
```

### Request body

| Element | Description | Type | Required |
| --- | --- | --- | :---: |
| `name` | Name of the playlist | string | Yes |
| `songIds` | IDs of the songs to add | array of integers | Yes |

### Sample request

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  -X POST "https://api.muzicplayz.com/v3/playlist" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name": "Morning Jazz", "songIds": [301, 302]}'
```

`Content-Type: application/json` tells the API the body is JSON.

### Response

`200 OK` returns the new [Playlist object](#playlist-object).

```json
{
  "id": 13,
  "name": "Morning Jazz",
  "songs": [
    {
      "id": 301,
      "title": "Sample Song",
      "artist": "Sample Artist"
    },
    {
      "id": 302,
      "title": "Another Sample Song",
      "artist": "Sample Artist"
    }
  ]
}
```

-----

## Returns a specific playlist - GET Specific Playlist

Gets a specific playlist.

### URL

```text
GET https://api.muzicplayz.com/v3/playlist/{playlist-id}
```

### Path parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | :---: |
| `playlist-id` | ID of the playlist to return | integer | Yes |

### Sample request

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist/12" \
  -H "Accept: application/json"
```

### Response

`200 OK` returns one [Playlist object](#playlist-object). It is a single object, not an array.

```json
{
  "id": 12,
  "name": "Morning Jazz",
  "songs": [
    {
      "id": 301,
      "title": "Sample Song",
      "artist": "Sample Artist"
    }
  ]
}
```

If the playlist does not exist, the API returns `404 Not Found`.

-----

## Deletes a specific playlist - DELETE Specific Playlist

Deletes a specific playlist.

### URL

```text
DELETE https://api.muzicplayz.com/v3/playlist/{playlist-id}
```

### Path parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | :---: |
| `playlist-id` | ID of the playlist to delete | integer | Yes |

### Sample request

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  -X DELETE "https://api.muzicplayz.com/v3/playlist/12" \
  -H "Accept: application/json"
```

### Response

`200 OK` means the playlist was deleted. The response has no body.

```http
HTTP/1.1 200 OK
```

If the playlist does not exist or is already deleted, the API returns `404 Not Found` with an [Error object](#error-object).

```json
{
  "errormsg": "Playlist not found."
}
```

-----

## Returns a specific playlist as Image - GET Specific Playlist as Image

Gets a specific playlist as an image.

### URL

```text
GET https://api.muzicplayz.com/v3/playlist/{playlist-id}/image
```

### Path parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | :---: |
| `playlist-id` | ID of the playlist to return | integer | Yes |

### Sample request

```bash
curl -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist/12/image" \
  -H "Accept: image/png" \
  -o playlist.png
```

The `-o` option saves the image to a file named `playlist.png`.

### Response

`200 OK` returns the image as binary data, not JSON. The `Content-Type` header is `image/png` or `image/jpeg`.

```http
HTTP/1.1 200 OK
Content-Type: image/png
```

If the playlist does not exist, the API returns `404 Not Found`.