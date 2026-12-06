# API Authentication

The Music API uses HTTP Basic authentication. Every endpoint requires it. Send your username and password in the `Authorization` header with every request.

> **Note:** The Music API is a sample project, so the credentials in these examples are placeholders.

## How it works

1. Join your username and password with a colon: `username:password`.
2. Encode the result in base64.
3. Send it in the header as `Authorization: Basic <encoded value>`.

For example, the username `user` and the password `pass` become:

```http
Authorization: Basic dXNlcjpwYXNz
```

curl does the encoding for you when you use the `-u` option.

## Make your first request

```bash
curl -i -u YOUR_USERNAME:YOUR_PASSWORD \
  "https://api.muzicplayz.com/v3/playlist?limit=10" \
  -H "Accept: application/json"
```

A successful request returns `200 OK` with a list of your playlists. See [Endpoints](endpoints.md) for every request you can make.

## Use https

Base64 is encoding, not encryption. Anyone who can see the header can decode your username and password. Always send requests over `https`, which encrypts the header while it travels. Never use `http`.

## Keep your credentials safe

- Never put your username or password in a URL.
- Never commit them to a repository. Store them in environment variables instead, for example `-u "$MUSIC_API_USER:$MUSIC_API_PASSWORD"`.
- Use the placeholders `YOUR_USERNAME` and `YOUR_PASSWORD` when you share code.

## Authentication errors

If your credentials are missing or invalid, the API returns `401 Unauthorized`.

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "errormsg": "Missing or invalid credentials"
}
```

To fix it:

1. Check that the request includes the `Authorization` header, or the `-u` option in curl.
2. Check that your username and password are correct.
3. Check that the request uses `https`.

## Related

- [Endpoints](endpoints.md)
- [Errors and status codes](errors.md)
- [Rate limits](rate-limits.md)