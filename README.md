# ProductGuru plugin for Claude

ProductGuru answers two everyday questions: "what is this product?" and "has it been recalled?". Give Claude a barcode (EAN-13, EAN-8 or UPC-A) and it returns the product name, brand, category and recorded specifications, plus any official recall or safety notice linked to that barcode, with the issuing government agency named and linked. You can also search recall notices by product type, brand or hazard.

This plugin bundles the public ProductGuru MCP server (`https://myproduct.guru/mcp`, read-only, no account or key) with a skill that tells Claude how to use it well: cite the agency, point to the agency's notice, remind users that a recall may cover only some batches, and never treat "not found" as "safe".

## Use
Ask, for example:
- "Is barcode 3000121297768 recalled?"
- "What product is EAN 5908274117071?"
- "Show recent recall notices for power banks."

## Data
The server receives only the tool input (a barcode or a search term), never your conversation. Per call it logs a salted hash of the client address, the input, the result and the latency, kept for 30 days, for rate limiting and abuse prevention. Full policy: https://myproduct.guru/privacy

## Limits
Informational only. No medical, legal or financial advice. Medicines are not covered. A product without a linked notice is not a safety guarantee; confirm any case with the issuing agency.

## Licence
The plugin files are MIT-licensed (see LICENSE). The licence does not cover the data the server returns.

Contact: support@myproduct.guru
