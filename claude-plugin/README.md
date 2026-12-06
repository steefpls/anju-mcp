# ANJU Singapore Property Search

This plugin adds ANJU's property-search skill to Claude and points Claude at ANJU's public connector. ANJU (anjuspace.com) is a Singapore property portal. With the connector, Claude can search ANJU's live listings of homes for sale and for rent in Singapore (HDB flats, condos, executive condos and landed houses) and help you decide between them.

## Install

In Claude Code:

```
/plugin install anju --marketplace steefpls/anju-mcp
```

On claude.ai and in Cowork, add the plugin from the directory, then turn the ANJU connector on from the plugin's Connectors tab.

## What it does

- `skills/anju-property-search` teaches Claude to set ANJU's search filters from your request (using the plain-words search only when the filters can't express it), to show you how ANJU read it (so you can correct it), to pick the right ANJU tool for comparing homes and for price-history, nearby and commute questions, and to offer the next step ANJU suggests.
- `.mcp.json` references ANJU's remote MCP server at `https://anjuspace.com/api/mcp`. It is read-only and needs no sign-in or API key.

The connector has seven read-only tools: plain-words search, filter search, one listing in full, compare two or three homes, HDB resale price history, what's near a home or place, and commute time. Full guide: https://anjuspace.com/help/mcp

## Use it

Ask in plain words, for example "3-room HDB near Tampines MRT under 600k", "HDB flats to rent near Bukit Batok MRT under $4,000", "compare the first two", "is that asking price fair for a 4-room flat in Punggol?" or "how long from there to Raffles Place?".

## Data

Your search words and the filters Claude derives from them are sent to ANJU at anjuspace.com to run the search. The connector sends no account details, because there is no sign-in. Results contain ANJU listing facts and links back to ANJU; they do not contain agents' phone numbers or emails. See the ANJU privacy policy at https://anjuspace.com/privacy and terms at https://anjuspace.com/terms.

## Support

Questions or problems: support@anjuspace.com. The plugin and connector are provided by Shark Bunny Studio Pte. Ltd., Singapore.
