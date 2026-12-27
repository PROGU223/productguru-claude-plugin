# ProductGuru plugin for Claude

ProductGuru answers two everyday questions: "what is this product?" and "has it been recalled?". Give Claude a barcode (EAN-13, EAN-8 or UPC-A) and it returns the product name, brand, category and recorded specifications, plus any official recall or safety notice linked to that barcode, with the issuing government agency named and linked. For a barcode it can also say which online marketplaces held it in their catalogue when ProductGuru last checked (eMAG Romania, Bulgaria and Hungary, Kaufland Germany, Allegro Poland), with a link and the date, and no prices. The answers contain no affiliate links. You can also filter recall notices by issuing country, date, category or brand, get the meaning of error codes of common household appliances (washing machines, dishwashers, dryers, ovens, fridges, boilers and more) from major brands with the checks the maker publishes, look up generic car OBD-II trouble codes and dashboard warning lights in general terms, and find repairers in the EU by postcode or, for about 3,200 towns and cities (most in France), by city name.

This plugin bundles the public ProductGuru MCP server (`https://myproduct.guru/mcp`, read-only, no account or key) with a skill that tells Claude how to use it well: cite the agency, point to the agency's notice, remind users that a recall may cover only some batches, and never treat "not found" as "safe".

## Use
Ask, for example:
- "Is barcode 3000121297768 recalled?"
- "What product is EAN 5908274117071?"
- "Where can I buy barcode 0818290018311, and has it been recalled?"
- "Recall notices for the brand IKEA published since 2024-01-01."
- "Toy recalls notified by Germany, newest first."
- "My Bosch dishwasher shows E15. What should I check?"
- "Where is the manual for my Bosch dishwasher SMS46MI08E?"
- "What energy class is the Bosch SMS4HMW09E dishwasher?"
- "My car shows P0420. What does it mean?"
- "A red oil light came on while driving. What now?"
- "Find a phone repair shop in Lyon."

## Tools
`product_lookup` (barcode), `where_to_buy` (barcode: recall check + marketplaces that list it, with links, no prices), `search` + `fetch` (words or barcode), `recall_search` (country, date, category, brand; a brand list may be incomplete), `repair_help` (household-appliance error codes, plus the EU repair-rights overview), `manual_lookup` (the maker's own manual or support page, by brand and model), `car_code` (car OBD-II trouble codes and warning lights, general information, not a diagnosis), `energy_label` (EU energy label data of a named model, from a copy of the European Commission's EPREL register), `repair_nearby` (repairers by city, postcode or location). All read-only.

## Data
The server receives only the tool input (a barcode, search words or filters, a location), never your conversation. It keeps a call log (tool, barcode, result, response time, salted hash of the client address or session) for 30 days for rate limiting and abuse prevention; search words are kept 14 days after anything that could identify a person is removed; a location is rounded to about 1 km and never stored. Like every request to the site, the call also appears in the web server log (IP address, time, no tool input), kept up to 90 days. Full policy: https://myproduct.guru/privacy

## Money
The answers contain no affiliate links, and nobody can pay to be listed or ranked higher. Pages on our website may show ads and affiliate links. We earn a commission on some of those links.

## Limits
Informational only. No medical, legal or financial advice; repair-rights answers are information, not legal advice. Medicines are not covered; medical and food-supplement products get no marketplace links. A product without a linked notice is not a safety guarantee; confirm any case with the issuing agency.

## Licence
The plugin files are MIT-licensed (see LICENSE). The licence does not cover the data the server returns.

Contact: support@myproduct.guru
