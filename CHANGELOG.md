# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.7.0, 2026-12-23

- Breaking: `RegisterQueueResponse.JSON200` and `RegisterQueueResponse.GetJSON200` return a different anonymous struct type because of the new `CanCreateCallsGroup` realm field, and `GetEvents200JSONResponseBodyEvents72.Data` has a different anonymous struct type for the same reason. Code that declares the old struct type must change.
- Added the `can_create_calls_group` realm setting, which controls who may create video call links. New fields: `CanCreateCallsGroup` on the anonymous realm struct in `RegisterQueue200JSONResponseBody` and on the `GetEvents200JSONResponseBodyEvents72.Data` struct.
- Added the union types `RegisterQueue200JSONResponseBody_RealmCanCreateCallsGroup` and `GetEvents200JSONResponseBody_Events_72_Data_CanCreateCallsGroup`, with the variants `RegisterQueue200JSONResponseBodyRealmCanCreateCallsGroup0` and `1` and `GetEvents200JSONResponseBodyEvents72DataCanCreateCallsGroup0` and `1`, plus their `As`, `From` and `Merge` methods. Variant 0 is a group ID, variant 1 has `DirectMembers` and `DirectSubgroups`.
- Updated doc comments for the video call endpoints, such as `CreateBigBlueButtonVideoCall`, `CreateConstructorGroupsVideoCall` and `CreateGoogleMeetVideoCall`. They now say the current user needs permission under the organization's `can_create_calls_group` setting. Before Zulip 14.0 (feature level 533) any user could create call links.

## v0.6.2, 2026-12-19

- Updated doc comments for `PrevRenderedContent` on the anonymous edit history struct in `MessagesBase` and for `OrigRenderedContent` on `GetEvents200JSONResponseBodyEvents38`. They now say the value is `null` when the server had not rendered that content, which is possible for messages from a data import.
- No exported API changed.

## v0.6.1, 2026-12-18

- Marked the `BasicBotBase` fields `DefaultAllPublicStreams`, `DefaultEventsRegisterStream` and `DefaultSendingStream` as deprecated in their doc comments. Zulip 14.0 (feature level 531) deprecated them and will remove them in a future release. Go tools such as staticcheck now flag uses of these fields.
- Clarified the doc comments of `DefaultEventsRegisterStream` and `DefaultSendingStream` on `BasicBotBase`: the value is the channel name.

## v0.6.0, 2026-12-11

- Added `DefaultCodeBlockLanguage` type, a string alias for the default Markdown code block language of a channel (new in Zulip 14.0, feature level 530).
- Added the `DefaultCodeBlockLanguage` field to `BasicChannel`, `BasicChannelBase`, `Subscription`, `CreateChannelFormdataBody`, `CreateChannelFormdataRequestBody`, `UpdateStreamFormdataBody`, `UpdateStreamFormdataRequestBody`, `SubscribeFormdataBody` and `SubscribeFormdataRequestBody`.
- Added the `DefaultCodeBlockLanguage` field to `RenderMessageFormdataBody` and `RenderMessageFormdataRequestBody`, to set the language used for code blocks that name none.
- Breaking: the anonymous struct behind `GetStreamsResponse.JSON200` and `RegisterQueueResponse.JSON200` gained a `DefaultCodeBlockLanguage` field. The Go type of these fields and of `GetStreamsResponse.GetJSON200` and `RegisterQueueResponse.GetJSON200` changed, so code that names that struct type must be updated. Code that only reads fields still compiles.
- Moved the pinned Go toolchain to 1.26.12 (`go.mod`, `Dockerfile.dev`) to pick up `net/http` fixes reported by `govulncheck`.

## v0.5.3, 2026-12-09

- Added support for the optional `Idempotency-Key` request header on `SendMessage` (Zulip 14.0, feature level 529). The doc comments on `SendMessage`, `SendMessageWithBody` and the matching `ClientInterface` methods now describe it. Before Zulip 14.0 the header was ignored.
- Added the types `IdempotencyKeyInUseError` and `InvalidIdempotencyKeyError`, each with an optional `IdempotencyKey` field.
- Added the field `SendMessageResponse.JSON409` and the method `SendMessageResponse.GetJSON409`, which hold the parsed HTTP 409 response.
- Added the type `SendMessage400JSONResponseBody4` for an invalid idempotency key, with `SendMessage400JSONResponseBody.AsSendMessage400JSONResponseBody4`, `FromSendMessage400JSONResponseBody4` and `MergeSendMessage400JSONResponseBody4`.

## v0.5.2, 2026-12-04

- Updated doc comments for the `DateJoined` and `IsImportedStub` fields on `UserBase` and on the anonymous user struct inside `GetOwnUserResponse`. They now say that users imported from another Zulip server keep their `DateJoined` value when the export records prior use, and that `DateJoined` is set on first login to the server for other users (Zulip 14.0).
- The comments also say that users imported before Zulip 12.0 (feature level 433) always have `IsImportedStub` set to `false`, and that before Zulip 14.0 the fields were updated only by a first web or desktop app login.
- No exported API changed.

## v0.5.1, 2026-12-01

- Updated doc comments for the video call endpoints `CreateBigBlueButtonVideoCall`, `CreateConstructorGroupsVideoCall`, `CreateGoogleMeetVideoCall`, `CreateNextcloudTalkVideoCall` and `CreateWebexVideoCall` on `ClientInterface` and `Client`. They now say the endpoint returns an error when its provider is not the organization's configured call provider (Zulip 14.0, feature level 528).
- Updated the doc comment for the `VideoChatProvider` event field to say only the configured video call provider can create calls.
- No exported API changed.

## v0.5.0, 2026-11-19

- Breaking: `RegisterQueueResponse.JSON200` and `RegisterQueueResponse.GetJSON200` return a different anonymous struct type because of the new `WebRightClickOpensMessageActionsMenu` field, so code that declares the old type must change.
- Added the web right click setting, which controls whether right-clicking a message opens the message actions menu instead of the browser's context menu (Zulip 14.0, feature level 526). New fields: `UpdateSettingsFormdataBody.WebRightClickOpensMessageActionsMenu`, `UpdateSettingsFormdataRequestBody.WebRightClickOpensMessageActionsMenu`, `UpdateRealmUserSettingsDefaultsFormdataBody.WebRightClickOpensMessageActionsMenu` and `UpdateRealmUserSettingsDefaultsFormdataRequestBody.WebRightClickOpensMessageActionsMenu`.

## v0.4.0, 2026-11-17

- Breaking: `SubscriptionPropertyValue1` is now an alias for `int` instead of `string`. Its doc comment now says it is the new integer value for the property. `SubscriptionPropertyValue.AsSubscriptionPropertyValue1`, `FromSubscriptionPropertyValue1` and `MergeSubscriptionPropertyValue1` use the new type, so code that passes or reads a string through them must change.
- `RegisterQueueResponse.JSON200` and `RegisterQueueResponse.GetJSON200` return a different anonymous struct type because of the new `WebLeftSidebarTopicsOrder` field, so code that declares the old type must change.
- Added the web left sidebar topics order setting. New fields: `Subscription.WebLeftSidebarTopicsOrder`, `UpdateSettingsFormdataBody.WebLeftSidebarTopicsOrder`, `UpdateSettingsFormdataRequestBody.WebLeftSidebarTopicsOrder`, `UpdateRealmUserSettingsDefaultsFormdataBody.WebLeftSidebarTopicsOrder` and `UpdateRealmUserSettingsDefaultsFormdataRequestBody.WebLeftSidebarTopicsOrder`.
- Added the types `SubscriptionWebLeftSidebarTopicsOrder`, `UpdateSettingsFormdataBodyWebLeftSidebarTopicsOrder` and `UpdateRealmUserSettingsDefaultsFormdataBodyWebLeftSidebarTopicsOrder`, with the constants `SubscriptionWebLeftSidebarTopicsOrderN0`, `N1` and `N2` and the matching `N1` and `N2` constants for the two request body types.
- Added `SubscriptionPropertyWebLeftSidebarTopicsOrder`, `SubscriptionPropertyValue2`, `SubscriptionPropertyValue.AsSubscriptionPropertyValue2`, `FromSubscriptionPropertyValue2` and `MergeSubscriptionPropertyValue2`.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859. The development image uses `golang:1.26.11-trixie`.

## v0.3.2, 2026-11-07

- Updated doc comments for `Client.ReactivateUser`, `ClientWithResponses.ReactivateUserWithResponse` and the matching `ClientInterface` and `ClientWithResponsesInterface` methods. They now say that reactivating a bot whose owner is deactivated makes the acting user the bot's owner and regenerates the bot's API key (Zulip 13.0, feature level 516, backported to 12.x at level 501). No types or signatures changed.

## v0.3.1, 2026-11-04

- Updated doc comments on `GetEvents200JSONResponseBodyEvents67` and its `Bot` and `UserId` fields. They now describe the bot instead of a deactivated bot. No types or signatures changed.

## v0.3.0, 2026-10-29

- Breaking: the `max_bulk_new_subscription_messages` field of the `RegisterQueueResponse.JSON200` struct was renamed. `MaxBulkNewSubscriptionMessages` is now `MaxBulkSubscriptionMessages`, with JSON name `max_bulk_subscription_messages`. It now also limits `send_messages_to_removed_subscribers` when unsubscribing. Code that reads the old field must change.
- `RegisterQueueResponse.JSON200` and `RegisterQueueResponse.GetJSON200` return a different anonymous struct type, so code that declares the old type must change.
- `UnsubscribeResponse.JSON200` and `UnsubscribeResponse.GetJSON200` also return a different anonymous struct type, because of the new `MessagesSentToRemovedSubscribers` field.
- Added `SendMessagesToRemovedSubscribers` to `UnsubscribeFormdataBody` and `UnsubscribeFormdataRequestBody`. It asks the server to send a direct message to users removed from a channel (Zulip 13.0, feature level 515).
- Added `MessagesSentToRemovedSubscribers` to the unsubscribe response, which reports whether those direct messages were sent.
- Updated doc comments for the unsubscribe request types to describe the new notification behavior.

## v0.2.0, 2026-10-28

- Breaking: the numbered union variants of the `GetEvents` response body (`GetEvents200JSONResponseBodyEvents11` and the other `GetEvents200JSONResponseBodyEvents<N>` types) were regenerated from the updated spec. Many were removed or reshaped, so code that names them must change. Examples: `GetEvents200JSONResponseBodyEvents12.Op` and `.Person`, `GetEvents200JSONResponseBodyEvents14.Presence`, `.Presences`, `.UserId` and `.Email`, and `GetEvents200JSONResponseBodyEvents15.Streams` no longer exist, along with their related `Op`, `Type` and `PresenceStatus` constants.
- Changed field types: `GetEvents200JSONResponseBodyEvents13.Person` is now `*User`, `GetEvents200JSONResponseBodyEvents37.Id` is now `*EventIdSchema`, and `GetEvents200JSONResponseBodyEvents16.Streams` and `GetEvents200JSONResponseBodyEvents22.Attachment` have new types.
- `RegisterQueueResponse.JSON200` and `RegisterQueueResponse.GetJSON200` return a different anonymous struct type, so code that assigns or declares the old type must change.
- Added the Google Meet video call endpoint: `Client.CreateGoogleMeetVideoCall`, `ClientWithResponses.CreateGoogleMeetVideoCallWithResponse`, `NewCreateGoogleMeetVideoCallRequest`, `ParseCreateGoogleMeetVideoCallResponse` and `CreateGoogleMeetVideoCallResponse`. The matching methods were added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added the event type constant `GetEvents200JSONResponseBodyEvents11TypeHasGoogleMeetToken`.

## v0.1.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The README names the spec's security scheme `BasicAuth` correctly.

## v0.1.0, 2026-10-17

- Added `zulip`, a REST client generated with oapi-codegen from Zulip's OpenAPI document (Zulip REST API, spec version 1.0.0, OpenAPI 3.0.1). It covers all 119 paths and 166 operations: messages, users, channels, subscriptions, events, organization settings and administration.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- A client template override encodes composite form values as JSON for Zulip, preserving union fields and honoring `application/json` field encoding. No source spec patch is required.
- `make generate` downloads the current spec from https://raw.githubusercontent.com/zulip/zulip/main/zerver/openapi/zulip.yaml and regenerates the client. The spec is not committed.
