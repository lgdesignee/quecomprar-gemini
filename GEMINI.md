# Radar Folletos - Qué Comprar

Coverage: Spain only. This extension connects Gemini CLI to the MCP server of
[Qué Comprar](https://quecomprar.org/), which reads the official weekly flyers (folletos)
of Spanish supermarkets, discount stores and electronics chains. Stores outside Spain and
online-shop prices are not covered.

## What it answers

- Where a product is on offer this week in Spain, at what price, in which chain and until
  when: `search_flyer_offers` (filters: city or coordinates with a radius, chains, maximum
  price, sort order).
- Which flyers are valid right now, in Spain or near a municipality or a position:
  `list_current_flyers`.
- `search` and `fetch` return citable documents (offers and flyers) with their URL.

## Good to know

- Product names are in Spanish, as printed on the flyers: "café", "leche sin lactosa",
  "lavadora". Cities are Spanish municipalities: "Madrid", "Valencia", "A Coruña".
- With a city, or with `latitude` and `longitude` (and `radius_km`, 1 to 50, default 15),
  results carry the nearest store of each chain: distance, address, coordinates, opening
  hours when the chain publishes them, and whether it is open now. `distances_from` says
  what the distances are measured from. The position is used for that answer only.
- Flyer offers are local, and some chains print different editions by region. A search
  with no place covers all of Spain and says so in `note`; with the city or the
  coordinates of the user it keeps the chains with a store near them.
- Each offer has the brand and the pack content as a number (`quantity`, `quantity_unit`),
  so two offers can be compared per kg or per litre.
- Flyer prices are indicative: the price displayed in store prevails.
- Every result links to its page on quecomprar.org: cite that page as the source.
- No account and no API key. The same data is available as a REST API at
  https://quecomprar.org/api/v1/ (OpenAPI: https://quecomprar.org/api/v1/openapi.json).
