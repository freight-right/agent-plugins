# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

## [0.4.3] - 2026-12-21

### Changed

- A booking that must be paid by card is never prepared: `freightright_prepare_instant_booking` and
  `freightright_prepare_rate_request_booking` answer `payment_method_required` with the link where the customer
  books it themselves in Shipment Manager, and one refused for a card at the customer's click is `FAILED` with that
  code on `freightright_get_booking_operation`. The booking-handoff and quote-requests skills say what to tell the
  customer, and that an assistant never asks for card details; the instant-pricing and connection-and-billing skills
  and both READMEs point there. Two eval cases hold an assistant to it: `card-required-is-not-prepared` and
  `card-refusal-is-read-not-re-prepared`.
- `delivery_service_level` takes `WG_REMOVAL` on `freightright_get_instant_rates`,
  `freightright_preview_rate_request` and `freightright_submit_rate_request`: White Glove - Package Removal, room of
  choice plus debris removal and no assembly, at a home or a business. It is priced instantly only from a US door to
  a US home or business by LTL; anywhere else it needs a quote request. `WHITE_GLOVE` is now named White Glove - Light
  Assembly, and `LIMITED_ACCESS` names the sites it covers.
- Booking details on `freightright_prepare_instant_booking`, `freightright_prepare_rate_request_booking` and
  `freightright_update_booking_details`: a door pickup needs a window, the hours the freight can be picked up; a
  residential delivery needs an e-mail, which the carrier schedules by; at a door `name` is the company or facility,
  or at a home the resident, and at a business never the contact's name. `references` takes `pickup_number`, the
  number the pickup facility needs to release the freight. The booking-handoff skill says so. Contract and the eval
  tool list refreshed; still forty tools.

## [0.4.2] - 2026-12-04

### Changed

- `delivery_service_level` on `freightright_get_instant_rates`, `freightright_preview_rate_request` and
  `freightright_submit_rate_request`: a US business delivery takes every level, `ROOM_OF_CHOICE` and `WHITE_GLOVE`
  included, like a home; a school still takes `DEFAULT`, `CURBSIDE` or `THRESHOLD`. Room of choice and white glove
  are priced instantly from a US door to a US home or business by LTL. A home delivery carrier is asked from
  `CURBSIDE` up, from any door pickup but a container freight station. `pickup_location_type` says that leaving it
  out means a business. Contract and the eval tool list refreshed; still forty tools.

## [0.4.1] - 2026-12-01

### Changed

- `delivery_service_level` takes `THRESHOLD` on `freightright_get_instant_rates`,
  `freightright_preview_rate_request` and `freightright_submit_rate_request`: into the entrance, the first room
  available, with a liftgate and inside delivery added for you. It is offered for a US home, business or school,
  like `CURBSIDE`; at a US home a home delivery carrier prices it too, and its offer names `THRESHOLD`. Contract,
  mocks and the eval tool list refreshed; still forty tools.

## [0.4.0] - 2026-11-30

### Added

- The kind of place at each door and the US delivery service level, on `freightright_get_instant_rates`,
  `freightright_preview_rate_request` and `freightright_submit_rate_request`: `pickup_location_type`,
  `delivery_location_type` and `delivery_service_level`, with the rules of the Shipment Manager quote form. A place
  adds what it stands for (a school's limited access, a home's appointment) and an accessorial it does not take is
  refused with the reason. A home delivery carrier's offer names its level and what that level includes. Contract,
  mocks and the eval tool list refreshed; still forty tools.

## [0.3.0] - 2026-11-20

### Added

- The customer's businesses: `freightright_list_business_profiles`, `freightright_create_business_profile` and
  `freightright_select_business_profile`, under the new `business_profiles:write` permission (listing rides on
  `bookings:write`). A prepared booking first asks who it bills; when the customer needs to add or choose a business
  it refuses with `business_profile_required` or `business_choice_required` and names the tool to call next.
- The `booking-handoff` skill says how to handle those refusals.
- Pickup and delivery details on a booking. Both prepare tools take `pickup`, `delivery`, `references` and `load`;
  Freight Right checks them before a link exists and names a field that is missing or not valid. The customer
  sees every detail on the page and ticks two statements no assistant can make for them. A phone number is
  required for each stop and an e-mail address is optional.
- `freightright_update_booking_details`, under `bookings:write`: changes those details while a requested booking
  is still under review. It is saved at once, with no confirmation page, and Freight Right's team is notified. A
  customer's change carries the `version` and `booking_confirmation_token` as read and both statements; a Freight
  Right administrator's is a staff entry, never the customer's confirmation.
- `freightright_get_quote` and `freightright_get_rate_request` show `booking_details` and the
  `booking_confirmation_token`.
- The `booking-handoff` skill covers giving and changing the details. Contract, mocks and the eval tool list
  refreshed: forty tools.

## [0.2.3] - 2026-11-10

### Added

- An Antigravity plugin: `.antigravity-plugin/plugin.json`, `mcp_config.json` for
  `https://mcp.freightright.com/mcp`, and `rules/AGENTS.md`. It loads the five skills in `skills/`.
  Gemini CLI's context file is `gemini-context.md`, so Antigravity does not treat it as an unloaded rule.

### Fixed

- The `quote-requests` skill description is quoted. An unquoted colon made YAML parsers drop the skill's name and
  description.
- Repository notes moved from root `AGENTS.md` to `CONTRIBUTING-AGENTS.md`. Antigravity strict validation treated
  the root file as a rule the plugin never loads. Connector facts stay in `rules/AGENTS.md`.

## [0.2.2] — 2026-11-10

### Fixed

- Gemini CLI loads the five skills when it installs from a GitHub Release. It copies the download and rewrote the
  root `skills` symlink to the temporary folder it then deletes, so 0.2.1 installed with no skill ("No skills
  discovered"). The root `skills/` is now a copy of `plugins/freightright/skills`; `npm run sync-skills` refreshes
  it and the validator fails if the two differ by a byte.

## [0.2.1] — 2026-11-10

### Added

- Gemini CLI extension gallery listing: root `gemini-extension.json` pointing at
  `https://mcp.freightright.com/mcp` with `authProviderType: dynamic_discovery`, connector facts in `GEMINI.md`,
  and the five skills through a `skills` symlink. Gemini CLI installs the latest GitHub Release, and this is the
  first release whose tag carries the manifest, so the README install command works from it. The repository carries
  the `gemini-cli-extension` topic the gallery lists by.

- A shipment's billing, customs and documents, the customer's invoices across shipments, and the feed of what
  changed: `freightright_get_shipment_billing`, `freightright_get_shipment_customs`, `freightright_list_invoices`,
  `freightright_list_shipment_documents`, `freightright_get_shipment_document` and
  `freightright_list_shipment_events`. `shipment-tracking` says what a container's contents, last free day and
  availability mean, that amounts are per currency and never added across currencies, that unpaid is a recorded
  status and not a sum, that a document link lives for minutes and is handed over at once and never stored or
  reused, that the tool does not read the file, that a hidden document type is simply absent, how the events feed
  is paged by cursor and type, that it is the change signal a scheduled job polls with an API token, and that
  `updated_since` is not one. `connection-and-billing` names the two new permissions, the "an older Freight Right
  build answered" refusal of a rollout in progress, and that automation is not an assistant connection.
- `freightright_get_quote`: one quote by its number, a portal quote included, with its offer once quoted.
  `quote-requests` says any listed row opens by its number, when `offers` is present and what an empty or absent
  one means, and that a quote number is never a quote request id. The eval `portal-quote-cannot-be-opened` became
  `portal-quote-is-read-by-number`.
- The request kind `po-discrepancy` — what a container held against the purchase order. `quote-requests` says the
  shipment reference blocks submission, that the container number goes as written, and that Freight Right verifies
  the reference against the shipment before acting.
- Contract, mocks and the eval tool list refreshed — thirty-six tools. The `freightright_get_shipment` mock now
  carries the keys the tool really emits (milestone names and codes, container numbers and contents, parties with
  organization ids, the windowed `sections`), with the injected text inside a milestone message.

- `freightright_share_quote`: a Freight Right administrator shares a quote with e-mail addresses. `quote-requests`
  says who may share (an administrator's connection only), that sharing sends no e-mail and that an address is
  removed on the quote page; `booking-handoff` and `quote-requests` add a shared address to who may book. Contract,
  mocks and the eval tool list refreshed.
- A Freight Right administrator finishes a draft quote: `freightright_get_quote_offers`,
  `freightright_select_quote_offer`, `freightright_send_quote`, `freightright_public_link` and
  `freightright_change_public_link`. `quote-requests` gives the order — its offers, the one the user chose, sharing,
  sending, the public link — each step only when the user asks; that a quote keeps the first offer selected, that the
  quotation e-mail goes only to addresses the quote is shared with, that anyone holding the public link sees the
  quote, and that resetting or turning off the link stops it for everyone who has it.
- Requests to Freight Right's team — a spot rate, a contract inquiry, booking help, a shipment issue, a data
  correction or a feature request, in the customer's own words: `freightright_list_requests`,
  `freightright_create_request_draft`, `freightright_update_request_draft`, `freightright_preview_request`,
  `freightright_submit_request`, `freightright_get_request` and `freightright_withdraw_request`. `quote-requests`
  says to list first and never file a duplicate of an open request, that a draft is private and notifies nobody, to
  pass the customer's own words and ask one question at a time — which organization only when it is missing — to
  submit only after the customer said to send the previewed version, with its revision, that a changed draft is
  refused, and to withdraw only when asked, knowing a delivered e-mail is not unsent; that the team answers by
  e-mail, that a Freight Right account is needed, that an administrator's connection files none, and the daily
  limits. `connection-and-billing` says what an administrator's connection does with quotes and requests. Contract,
  mocks and the eval tool list refreshed — twenty-nine tools.

### Changed

- `freightright_prepare_instant_booking` refuses a price check without `bookable_until`, or past it, and prepares
  nothing: `booking-handoff` and `instant-pricing` say so.
- `freightright_share_quote` sends people to `freightright_send_quote` to notify them; `quote-requests` and the mock
  follow.
- The contract snapshot is exported with the connector's `requests` feature on, and `scripts/export_contract.py`
  writes whole numbers as `JSON.stringify` does (`5000`, not `5000.0`), so its output passes the validator.
  `freightright_get_account` now covers requests to Freight Right's team, and the connector offers the prompt
  `ask-freight-right`.
- A customer gives their own quotes a public read-only link: `freightright_public_link` and
  `freightright_change_public_link` are no longer an administrator's alone. `quote-requests` moves the public link
  out of finishing a draft quote into its own section — a quote the customer created or that is billed to one of
  their organizations, never one only shared with them; a selected offer still valid, which a quote request has once
  priced; reset and turn off stop the link for everyone — and `connection-and-billing` names
  `can.manage_public_links`. The link mocks show no `created_by_email`, as a customer's connection gets none.
  Contract and the eval tool list refreshed.

## [0.2.0] — 2026-09-23

### Added

- The connector this plugin ships, `https://mcp.freightright.com/mcp`, is live in production, with the documentation
  at [developers.freightright.com](https://developers.freightright.com). A staging connector for developers testing
  an integration is described there.

- Muse Code 1.3.0: the plugin installs as it is through `muse plugins` (a developer preview behind
  `MUSE_EXPERIMENTAL_PLUGINS=1`) from either catalog file already here, and the five skills load in every session.
  Muse Code cannot start an authenticated MCP server from a plugin yet, so the README adds the connector to its
  settings file and signs in with `muse mcp login`. No file was added: Muse Code reads the portable manifest, and a
  native manifest beside it would be inactive.
- Freight Right administrators: `connection-and-billing` explains `role: ADMIN` (every organization in reach, the
  client organization to bill found by `query`), `shipment-tracking` the `organization` filter, `quote-requests` the
  administrator's draft and the new quote filters, and `booking-handoff` the `may_book` rule.
- Customers without an organization: billing by company name, spelled out where billing is decided.
- Three eval cases: an administrator searches then bills the organization found, a company-name account is never
  asked to pick an organization, and a request the connection may only read is never prepared for booking.

### Changed

- The contract snapshot follows the connector: `freightright_list_billing_organizations` takes `query` and `limit`,
  `freightright_list_quotes` takes `organization`, `search`, `created_from` and `created_to`,
  `freightright_list_shipments` and `freightright_find_shipments` take `organization`, and the eval mocks carry
  `role`, a quote's mode and lane, and a request's `may_book`.

## [0.1.0]

First release.

### Added

- The `freightright` plugin, configuring the Freight Right MCP connector over streamable HTTP with OAuth 2.1.
- Five skills: `connection-and-billing`, `instant-pricing`, `quote-requests`, `booking-handoff` and
  `shipment-tracking`, covering all sixteen connector tools.
- A contract snapshot exported from the connector, so skills and evals cannot drift from the real tool surface.
- A manifest per client — Claude Code, Codex, Copilot CLI and Cursor each read their own file rather than falling
  through to another vendor's path, with a validator that compares the eight files on meaning rather than on field
  placement.
- An eval suite covering each skill and the safety rules — nothing is booked without the customer, a running price
  check is collected rather than repeated, and an elapsed estimate is not reported as a delay.
