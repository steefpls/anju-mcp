# ANJU Singapore Property Search

ANJU (anjuspace.com) is a Singapore property portal. This plugin connects Claude to ANJU's live real estate listings: HDB flats, condos and apartments, executive condos (ECs) and landed houses in Singapore, for sale or for rent, whole homes or rooms. It adds ANJU's property-search skill and points Claude at ANJU's connector.

## Install

In Claude Code:

```
/plugin install anju --marketplace steefpls/anju-mcp
```

On claude.ai and in Cowork, add the plugin from the directory, then turn the ANJU connector on from the plugin's Connectors tab.

## What you can ask

- Find a home to buy or rent: "3-room HDB near Tampines MRT under 600k", "a whole HDB flat to rent near Bukit Batok MRT, max $4,000 a month", "freehold condo in district 10 or 11 under $2.5 million".
- One home in full: price, size, tenure, lease, photos, and the MRT/LRT stations and schools within 1 km.
- Two or three homes side by side: price, price per sqft, floor area, bedrooms, bathrooms, lease left, year built and walk to MRT.
- HDB resale prices for a town and flat type (data.gov.sg), and where an asking price sits: "is 650k fair for a 4-room flat in Punggol?"
- What is near a home or place: MRT/LRT stations, schools, hawker centres, clinics and sport centres.
- Commute time from a home to work or school by public transport, car, on foot or by bike (OneMap).
- With your ANJU account (optional): save homes to your shortlist, keep one saved search for homes for sale with a weekly email of new matches, and send an enquiry or viewing request to a listing's agent. An enquiry or viewing request is sent only after you say yes to its preview, and the agent gets an anonymous brief, never your name, email or phone.

## What it does

- `skills/anju-property-search` teaches Claude to set ANJU's search filters from your request (using the plain-words search only when the filters can't express it), to show you how ANJU read it (so you can correct it), to pick the right ANJU tool for comparing homes and for price-history, nearby and commute questions, and to offer the next step ANJU suggests.
- `.mcp.json` references ANJU's remote MCP server at `https://anjuspace.com/api/mcp`. Searching needs no sign-in or API key; the shortlist, saved-search and enquiry tools ask you to sign in to ANJU.

Full guide: https://anjuspace.com/help/mcp

## Data

Your search request and the filters Claude sets from it are sent to ANJU at anjuspace.com to run the search. Without sign-in, no account details are sent. If you sign in, your shortlist, saved search and enquiries are kept in your ANJU account. Results contain ANJU listing facts and links back to ANJU; they never contain agents' phone numbers or emails. See the ANJU privacy policy at https://anjuspace.com/privacy and terms at https://anjuspace.com/terms.

## Support

Questions or problems: support@anjuspace.com. The plugin and connector are provided by Shark Bunny Studio Pte. Ltd., Singapore.
