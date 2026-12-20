---
name: anju-property-search
description: Searches ANJU (anjuspace.com) for Singapore property to buy or rent (HDB flats, condos and apartments, executive condos, landed houses, rooms for rent) and helps the user decide between them. Sets ANJU's search filters from the user's request first and uses the plain-words search only when the filters cannot express the request. Use when the user wants to find, shortlist or compare homes, flats or apartments in Singapore, or asks about HDB resale prices, homes near an MRT station or school, what is near a home, or commute time. Singapore and ANJU's own listings only.
---

# ANJU property search (Singapore)

ANJU's connector has seven read-only tools over ANJU's live Singapore listings that need no sign-in. Searching: `search_listings` (filters) and `search_listings_natural_language` (plain words). Deciding: `get_listing`, `compare_listings`, `hdb_price_history`, `explore_area`, `commute_time`. With the user's ANJU sign-in it also has tools for their shortlist, one saved search for homes for sale, and enquiries or viewing requests to a listing's agent; an enquiry or viewing request is sent only after the user says yes to its preview. The user's explicit instructions take priority over this guidance.

## 1. Search with filters first

Use `search_listings` whenever the request can be expressed in its filters, which covers most requests. Set the filters yourself from what the user said:

| User says | Filter |
|---|---|
| buy / rent, "monthly", "to let" | `mode`: `buy` or `rent` (ask if unclear) |
| HDB, condo, EC, landed | `property_types`: `HDB`, `Condo` (includes ECs), `EC`, `Landed` |
| "3-room", "4 or 5 room" | `hdb_flat_types`: `3 Room`, `4 Room`, `5 Room`, `Executive`, ... |
| semi-d, terrace, maisonette | `flat_models`: `Semi-Detached House`, `Terraced House`, `Maisonette`, ... |
| an HDB town ("AMK", "Tampines") | `towns`: exact name, e.g. `Ang Mo Kio` |
| "D9", "district 10" | `districts`: `D09`, `D10` |
| a station, school, mall, address, postal code | `near_place` (one place) and optional `radius_km` |
| "in Tiong Bahru" (an area by its boundary) | `inside_place` |
| near any primary school / hawker / park | `near_categories`: e.g. `[{"category":"primary-school"}]`, `kopitiam`, `park`, `mall`, `clinic` |
| "under 600k", "below $4k a month" | `max_price_sgd`: `600000` (full price to buy), `4000` (monthly rent) |
| "3 bedrooms", "2 or 3 bedrooms" | `min_bedrooms` / `max_bedrooms` (for HDB use `hdb_flat_types`) |
| size | `min_size_sqft` / `max_size_sqft` (1 sqm = 10.764 sqft) |
| "near MRT", "5 min walk" | `max_mrt_walk_minutes`: `10`, `5` |
| freehold, lease left, age | `tenure`, `min_lease_years_left`, `built_after_year` |
| high floor | `min_floor` (buy) or `floor_levels` (rent) |
| a room, master room | `room_types`: `room`, `master`, `common`, `whole` (rent only; unset = whole homes) |
| new launch / resale | `project_status`: `new` or `resale` |
| good value | `good_value: true` |
| cheapest first, closest to MRT | `sort`: `priceAsc`, `priceDesc`, `sizeDesc`, `mrtNear` |

- Set only what the user asked for. Never add a budget, place or room count they did not give.
- Every filter is a must-have. Put a filter's name in `would_like` when the user only prefers it ("ideally", "a plus", "if possible"); would-likes rank homes and never hide one. `nice_to_have` counts less.
- Example: "4-room HDB in Punggol under 650k, ideally near a primary school" is `{"property_types":["HDB"],"hdb_flat_types":["4 Room"],"towns":["Punggol"],"max_price_sgd":650000,"near_categories":[{"category":"primary-school"}],"would_like":["near_categories"]}`.

## 2. Plain words only when the filters cannot say it

Use `search_listings_natural_language` only when the request cannot be expressed in the filters: "not" something, price per sqft, bathrooms, furnishing, pets or cooking, several places at once, or a request too vague to set filters for. In `query`, describe the home the user wants as a short plain-language search description: keep every criterion they gave (place, budget, size, type, must-haves, deal-breakers) and add none, in any language, with `mode`. Its reply includes `as_filters`; to change one thing afterwards, edit `as_filters.arguments` and call `search_listings`.

## 3. Show how ANJU read the request

Every search reply has `interpreted_as`. Show it to the user in plain words before or with the homes ("ANJU searched for: 3 Room HDB, within 1 km of Tampines MRT, up to S$600,000").

- If ANJU clearly misread the request (wrong town or place, wrong type of home, rooms instead of a whole unit, buy instead of rent), run ONE corrected search without asking and say what you corrected. If the second search is still wrong, show it and ask.
- Otherwise offer a narrower or wider search in one sentence. Do not run it unasked.
- When few or no homes match, `suggestions` says which filter to relax. Offer that; never drop a filter silently.
- If a place is unknown or ambiguous (`place-not-found`, `place-ambiguous`), show the `candidates` and ask which one.

## 4. Helping the user decide

- The user names two or three homes, or asks which is better: `compare_listings` with their ids or urls.
- Travel time to work or school: `commute_time` with the home (`listing`) and `to`. Ask where "work" is first.
- What is nearby: `explore_area`. More on one home: `get_listing`.
- Is an HDB price fair, or recent HDB resale prices: `hdb_price_history` (HDB only).
- Replies carry `suggested_next_steps`; offer one or two, and call one only when the user says yes.

## 5. Reporting results

- At most 5 homes come back per search. If `total` is larger, say "showing N of M" and offer a narrower search or another sort. There is no paging.
- Rents are per month; say so. Sale prices are the full asking price.
- Give each home's ANJU link (`url`). The user contacts the agent on the ANJU page; the connector gives no agent phone numbers or emails, so never guess one.
- Use only what the result fields state. ANJU does not give loan, tax or rental-yield figures; do not work them out.
- On `rate-limited`, tell the user to wait the stated time (or use anjuspace.com) and do not retry straight away.
- Singapore and ANJU's own listings only. Links to other property portals are refused (`portal-link-refused`).
