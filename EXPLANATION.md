# Explanation

## What was the bug?

When `oauth2_token` was a plain `dict` instead of an `OAuth2Token` object, the client skipped
the token refresh entirely and never set the `Authorization` header — causing API requests to go
out unauthenticated.

## Why did it happen?

The original refresh condition in `Client.request()` was:

```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
):
```

A non-empty `dict` is truthy, so `not self.oauth2_token` is `False`. The second branch only
runs when the token is already an `OAuth2Token` instance — a `dict` is not, so it was skipped
too. Both checks failed silently, `refresh_oauth2()` was never called, and no header was set.

## Why does the fix solve it?

A single clause was added to the condition:

```python
if not self.oauth2_token or not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired:
    self.refresh_oauth2()
```

`not isinstance(self.oauth2_token, OAuth2Token)` explicitly catches any token that is not a
proper `OAuth2Token` — including a `dict`. This forces a refresh, after which `as_header()` runs
and the `Authorization` header is correctly set.

## Tests added

- **`test_api_request_refreshes_when_token_is_dict`** — dict with `expires_at=0`; failed before the fix, passes after.
- **`test_api_request_refreshes_when_token_is_expired_dict`** — dict with a future `expires_at`; confirms the bug was about wrong type, not just expiry.

## One edge case still not covered

A valid `OAuth2Token` with `access_token=""`. It passes all checks but `as_header()` returns
`"Bearer "` — an invalid header — with no test catching it.
