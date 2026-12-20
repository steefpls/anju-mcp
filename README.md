# ANJU Singapore Property Search for AI assistants

<img src="assets/icon-512.png" alt="ANJU" width="96" height="96" align="right">

[ANJU](https://anjuspace.com) is a Singapore property portal. Its public MCP server lets ChatGPT, Claude, Gemini and any other MCP client search the real estate listed on ANJU, for sale and for rent (HDB flats, condos and apartments, executive condos and landed houses, and rooms to rent), check HDB resale prices, MRT, schools and commute times, and help a user decide between homes.

This repository holds the connection files only: no app code. The server itself runs at:

```
https://anjuspace.com/api/mcp
```

Streamable HTTP. The search tools are read-only and need no sign-in or API key; the account tools use ANJU's OAuth sign-in. Full guide: **https://anjuspace.com/help/mcp**

## Tools

| Tool | What it does |
|---|---|
| `search_listings_natural_language` | Reads a plain-language description of the home wanted, in English or Chinese, when the request is fuzzy or full of trade-offs, shows how it understood it, and returns up to five matching homes. |
| `search_listings` | The same search with exact filters, used first for most requests: home type, flat or house type, town, district or neighbourhood, a place such as an MRT station, school or address, near a primary school or mall, price, bedrooms, size, walk to MRT, lease, floor, whole unit or room, and which of these are must-haves or only preferences. |
| `get_listing` | One home in full: price, size, tenure and lease, photos, and the MRT stations and schools within 1 km. |
| `compare_listings` | Two or three homes side by side: price, price per sqft, floor area, bedrooms, bathrooms, lease left, year built and walk to MRT, with a best marked for price, price per sqft, size and walk to MRT when one home is clearly ahead. |
| `hdb_price_history` | Recent HDB resale prices for a town and flat type (data.gov.sg), and where an asking price sits among them. |
| `explore_area` | MRT and LRT stations, schools, hawker centres, clinics and more near a home or place. |
| `commute_time` | Travel time from a home or place to where the user goes, by public transport, car, on foot or by bike (OneMap). |
| Account tools (sign-in) | The user's shortlist (`get_shortlist`, `add_to_shortlist`, `remove_from_shortlist`), one saved search for homes for sale with an optional weekly email (`save_search`, `get_saved_search`, `set_search_alerts`, `delete_saved_search`), and enquiries or viewing requests to a listing's agent (`enquire_about_listing`, `request_viewing`, `list_my_enquiries`). An enquiry or viewing request is sent only after the user confirms its preview; the agent gets an anonymous brief. |

Every reply carries `suggested_next_steps` so the assistant can offer the natural next action. Results link back to ANJU; agents' phone numbers and email addresses are never returned. At most five homes per search, and per-user usage limits apply.

## Add it to your assistant

- **ChatGPT**: add "ANJU Singapore Property" from ChatGPT's plugin directory (chatgpt.com/plugins).
- **Claude**: add "ANJU - Singapore Property Search" from Claude's connector directory: https://claude.ai/directory/anju. For Claude Code, install the plugin in this repo:

  ```
  /plugin install anju --marketplace steefpls/anju-mcp
  ```

- **Gemini CLI**:

  ```
  gemini extensions install https://github.com/steefpls/anju-mcp
  ```

- **Any MCP client**: point it at `https://anjuspace.com/api/mcp` (Streamable HTTP). It is also listed in the official MCP Registry as `com.anjuspace/property-search`.

## What is in this repository

| Path | For |
|---|---|
| `server.json` | The MCP Registry entry. |
| `gemini-extension.json`, `GEMINI.md` | The Gemini CLI extension and the guidance it gives the model. |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repo. |
| `claude-plugin/` | The Claude plugin: ANJU's search skill and a reference to the connector. |
| `assets/` | ANJU's app icon, 1024 and 512 px PNG. |

## Data and privacy

The search request and the filters derived from it are sent to ANJU to run it. Searching needs no sign-in, so no account details are sent; the account tools act only for a user who signs in to ANJU. Usage limits use hashed identifiers. See the [privacy policy](https://anjuspace.com/privacy) and [terms](https://anjuspace.com/terms).

## Support

support@anjuspace.com. Provided by Shark Bunny Studio Pte. Ltd., Singapore. The files in this repository are MIT licensed (see `LICENSE`); ANJU's name and logo are not licensed for other use.
