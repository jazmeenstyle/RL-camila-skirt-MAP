# Camila Skirt Knowledge Graph

A concept demo. It shows how one product record, built on the LGPP metadata application profile, serves a luxury fashion house's internal teams (Fashion house view) and outside readers of a Digital Product Passport (Passport view).

- **Fashion house view:** Design, the Product Manager, the Fabric Lead, Sustainability and Marketing each ask questions only a connected record can answer: who made a call and when, what it cost, which supplier to call, and what is at risk. The knowledge graph lights up the facts behind each answer, and clicking any box explains what it is and why it matters.
- **Passport view:** a public view for anyone who scans the QR code, and a restricted view for regulators, both drawn from the same record. The public view includes a ZIP code search that opens the Ralph Lauren store locator, so an owner can book an appointment to return the skirt.

Production and supplier history follows W3C PROV-O: each step is an activity with a start and end time, linked to the factory or employee responsible. Every record can be read as Turtle, JSON-LD or PROV-N. The data model also draws on DCMI Metadata Terms, schema.org, the GS1 Web Vocabulary, Costume Core and Wikidata, plus a small set of local terms.

Style name, number, brand, materials, care, origin and in-store availability come from Ralph Lauren's public website product page; the Instagram reel, the Who What Wear review, the Aari embroidery sources and the dye house’s public Open Supply Hub data are real; the dye house’s role in making this skirt, its lab dips, shade bands, review dates and employee IDs are illustrative; the review and its runway photo are linked, not copied. GTINs, the Art Deco aesthetic design inspiration, the Niagara Mohawk Building design inspiration, the Pantone code, facilities, certificates, test results, production dates, factory and employee details, development documents, suppliers, liabilities, the NFC tag and the proposed copy are illustrative samples, not Ralph Lauren data. This project is not affiliated with or endorsed by Ralph Lauren Corporation.

Everything runs from one file, `index.html`.
