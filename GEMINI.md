# ANJU Singapore property search

The `anju` MCP server searches the Singapore homes listed on ANJU (anjuspace.com), for sale and for rent: HDB flats, condos, executive condos (EC) and landed houses. The seven search tools are read-only and need no sign-in; the shortlist, saved-search and enquiry tools need the user's ANJU sign-in. Singapore only, ANJU's own listings only.

## Which tool

- First, whenever the request fits its filters (most requests): `search_listings`. Set only what the user said: `property_types` HDB/Condo/EC/Landed, `hdb_flat_types` like `4 Room`, `flat_models`, `towns`, `districts` `D01`-`D28`, `near_place` (a station, school, mall, landmark, address or postal code, with `radius_km`), `inside_place` (a neighbourhood), `near_categories` (e.g. `primary-school`), `min_price_sgd`/`max_price_sgd` as full SGD for a sale and monthly SGD for a rental, bedrooms, size, MRT walk, lease, floor, `room_types` for a room rental, `sort`. Put what the user only prefers in `would_like`: it ranks and never hides a home. No model call.
- When unsure how to set the filters, or the request is fuzzy or full of trade-offs: `search_listings_natural_language` with `query` set to a short plain-language description of the home wanted (every criterion the user gave, none added; English or Chinese) and `mode` `buy` or `rent`. Its `as_filters` is the same reading as `search_listings` arguments, for any change afterwards.
- One home in full: `get_listing` with the `id` or `url` from a result.
- Two or three homes side by side: `compare_listings` with `listings`.
- Is an HDB asking price fair, recent resale prices: `hdb_price_history` (HDB only; data.gov.sg).
- What is near a home or place: `explore_area`.
- Travel time from a home or place: `commute_time` (`to` is required).

## How to answer

- Show the user how ANJU read the request (`interpreted_as`, with each criterion's priority). If ANJU clearly misread it (wrong town, type of home, rooms vs whole unit, buy vs rent), run ONE corrected search without asking and say what you corrected. If it could just be narrower or wider, offer that search in a sentence; do not run a second search unasked. Search again unasked also after zero results or an unknown or ambiguous place.
- At most five homes come back per search. Say "showing N of M" when `total` is larger.
- Give each home's ANJU link. Agents are contacted on the ANJU page; ANJU never returns agent phone numbers or emails, so never invent them.
- Offer one of the reply's `suggested_next_steps` (each is `{offer, tool, arguments, needs, url}`); call it only when the user agrees, after asking for anything in `needs`.
- On `rate-limited`, tell the user to wait the `retry_after_seconds` and do not retry straight away.

Guide: https://anjuspace.com/help/mcp. Support: support@anjuspace.com.
