---
icon: ballot
---

# Changelog

## 17/12/2026

* The [#authorization-endpoint](getting-started/generating-tokens-oauth2-flow.md#authorization-endpoint "mention") now requires `redirect_uri` to exactly match one of your app's registered redirect URIs. Prefix matching is no longer supported.
* The [#revoke-token-endpoint](getting-started/generating-tokens-oauth2-flow.md#revoke-token-endpoint "mention") has various changes:
  * Client credentials are now required to invoke this endpoint. They must be sent via Basic Auth request headers.
  * Tokens now must be sent in the request body as `application/x-www-form-urlencoded` . Tokens sent by query string are no longer supported.
  * Revoking either the access token or the refresh token now revokes both.
  *   The optional hint parameter is  `token_type_hint` (previously documented incorrectly as `token_hint_type`). If used, it must be sent in the request body.



## 11/08/2026

* The `active_subscribers_count` field on the [Get Channels endpoint](https://docs.kick.com/apis/channels#get-public-v1-channels) now includes active gifted subscriptions, matching the subscriber count shown on Kick. Previously only paid subscriptions were counted.
* Added a new `active_gifted_subscribers_count` field to the same endpoint so apps can differentiate gifted subscriptions from paid ones.

## 03/07/2026

* Added endpoint to get [Livestreams by user IDs](https://docs.kick.com/apis/livestreams#get-public-v1-users-livestreams). Livestreams V1 should now be completely migrated off.

## 23/06/2026

* Added pagination supported [Livestreams V2 endpoint](apis/livestreams.md#get-public-v2-livestreams).
* The [Livestreams V1 endpoint](apis/livestreams.md#get-public-v1-livestreams) is now deprecated.

## 15/01/2026

* Added new [Categories V2 endpoint](apis/categories.md#get-public-v2-categories) which includes improvements like more explicit filters and pagination.
  * As a result, the V1 endpoints for Categories are now deprecated and will be removed in due time.
* The existing [Token introspect endpoint](apis/users.md#post-public-v1-token-introspect) is now deprecated, the [new endpoint](getting-started/generating-tokens-oauth2-flow.md#token-introspect-endpoint) has moved under `/oauth` instead of `/public`
* You can now test APIs directly via the Kick Dev Docs UI. See [here](apis/faqs.md#can-i-test-the-apis-without-hosting-an-app) for more information.
* Added [Channel Reward Redemptions APIs](apis/channel-rewards.md#get-public-v1-channels-rewards-redemptions), including:
  * Fetching redemptions by ID, by a particular status and by specific reward
  * Accepting pending redemptions
  * Rejecting pending redemptions

## 19/12/2025

* Disabling webhooks for your app will now automatically unsubscribe it from all webhook events it is currently listening to.
* Updating custom tags via the [#patch-channels](apis/channels.md#patch-channels "mention") endpoint should now work correctly.
* The [#get-livestreams](apis/livestreams.md#get-livestreams "mention") endpoint now also returns the broadcaster's profile picture.

## 12/12/2025

* Apps that continually fail to process a webhook event for over a day will now have their app automatically be unsubscribed from receiving that webhook event. More info [here](events/webhook-security.md#disabling-of-webhooks)
* Endpoints returning profile pictures should now return the correct profile pictures
* Endpoints returning categories should now return the correct category details

## 03/12/2025

* Added [Channel Rewards APIs](apis/channel-rewards.md)
* Added [Channel Reward Redemption Updated webhook event](events/event-types.md#channel-reward-redemption-updated)

## 02/12/2025

* Added delete app functionality
* Added `DELETE /chat/:message_id` endpoint

## 27/11/2025

* Added `pinned_time_seconds` field to `kicks.gifted` event payload

## 25/11/2025

* Made refresh tokens reusable/flexible
* Added tags and `viewer_count` to `GET /categories/:id`

## 21/11/2025

* Added `custom_tags` to `GET /livestreams`
* Added `custom_tags` to `GET /channels`

## 27/10/2025

* Added `GET /kicks/leaderboard` endpoint

## 21/10/2025

* Added `kicks.gifted` webhook event

## 20/08/2025

* Added `replies_to` field on chat message sent event

## 28/07/2025

* Allow multiple `broadcaster_user_id` params on livestreams

## 22/07/2025

* Added `created_at` to chat message payload

## 23/05/2025

* Added moderation banned webhook event

## 21/05/2025

* Added moderation endpoints

## 05/05/2025

* Added livestream metadata webhook event

## 15/04/2025

* Added reply chat message

## 08/04/2025

* Added get channels by slug
* Added thumbnail to channels response

## 07/04/2025

* Added `expires_at` to channel subscriptions payload
* Added identity object to chat sender payload

## 01/04/2025

* Added livestreams endpoint
