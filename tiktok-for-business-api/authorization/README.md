---
title: TikTok for Business Authorization API
description: "OAuth 2.0 long-term access token exchange, token revocation, authorized advertiser listing, and user profile lookup."
---

# TikTok for Business Authorization API

OAuth 2.0 long-term access token exchange, token revocation, authorized advertiser listing, and user profile lookup. (5 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Obtain Long-Term Access Token (/oauth/token/)](operations/oauth-token.json) (POST /oauth/token/)：Obtain a long-term access token with `Content-Type` as `application/x-www-form-urlencoded` or `application/json`. *(Permission: `No permission needed`)*
- [Obtain Long-Term Access Token (/oauth2/access_token/)](operations/oauth2-access-token.json) (POST /oauth2/access_token/)：Obtain a long-term access token with `Content-Type` as `application/json`. *(Permission: `No permission needed`)*
- [Get authorized ad accounts](operations/oauth2-advertiser-get.json) (GET /oauth2/advertiser/get/)：Get a list of advertisers that have granted you the permission to manage their accounts on their behalf. *(Permission: `Ad Account Management > Ad Account Information > Read Ad Account Information`)*
- [Revoke a long-term access token](operations/oauth2-revoke-token.json) (POST /oauth2/revoke_token/)：Revoke a long-term access token. *(Permission: `No permission needed`)*
- [User](operations/user-info.json) (GET /user/info/)：Get authorized user by access token. *(Permission: `-`)*
