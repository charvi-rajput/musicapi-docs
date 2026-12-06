# Quickstart Guide

Make your first calls to the Music API in a few minutes. You will create a playlist, read it back, download it as an image and delete it.

> **Note:** The Music API is a sample project, so the credentials and IDs in these examples are placeholders.

## Before you start

- Your username and password. The API uses HTTP Basic authentication. See [Authentication](../api/authentication.md).
- `curl`, in a Unix-style shell. In Windows PowerShell, use `curl.exe` instead of `curl`.

Every request goes to this base URL over `https`:

```text
https://api.muzicplayz.com/v3
```

The `-u` option in each command sends your credentials. Replace `YOUR_USERNAME` and `YOUR_PASSWORD` with your own.

## Step 1: Create a playlist

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  -X POST "https://api.muzicplayz.com/v3/playlist" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name": "Chill Vibes", "songIds": [22, 3]}'
```

The API returns `200 OK` and the new playlist. Note the `id`. You need it in the next steps. In this guide it is `13`.

```json
{
  "id": 13,
  "name": "Chill Vibes",
  "songs": [
    {
      "id": 22,
      "title": "Sample Song",
      "artist": "Sample Artist"
    },
    {
      "id": 3,
      "title": "Another Sample Song",
      "artist": "Sample Artist"
    }
  ]
}
```

## Step 2: Fetch your playlists

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist?limit=10" \
  -H "Accept: application/json"
```

The API returns `200 OK` and an array of your playlists, with up to 10 playlists. Your new playlist is in the array.

## Step 3: Fetch a specific playlist

Replace `13` with the `id` from Step 1.

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist/13" \
  -H "Accept: application/json"
```

The API returns `200 OK` and the one playlist, the same object as in Step 1.

## Step 4: Fetch the playlist as an image

```bash
curl -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist/13/image" \
  -H "Accept: image/png" \
  -o playlist.png
```

The API returns `200 OK`, and the `-o` option saves the image to `playlist.png`.

## Step 5: Delete the playlist

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  -X DELETE "https://api.muzicplayz.com/v3/playlist/13" \
  -H "Accept: application/json"
```

The API returns `200 OK` with no body. The playlist is deleted.

Send the same request again, and the API returns `404 Not Found`, because the playlist no longer exists.

```json
{
  "errormsg": "Playlist not found."
}
```

## If something goes wrong

| Status | Meaning | What to do |
| --- | --- | --- |
| `401` | Your credentials are missing or invalid. | Check the `-u` option and your username and password. |
| `404` | The playlist does not exist or is already deleted. | Check the ID in the URL. |
| `429` | You sent too many requests. | Wait the number of seconds in the `Retry-After` header, then retry. |

## Next steps

- [Endpoints](../api/endpoints.md): every request, parameter and response
- [Errors and status codes](../api/errors.md)
- [Rate limits](../api/rate-limits.md)
- [API Explorer](../api/api-explorer.md): try the endpoints in your browser