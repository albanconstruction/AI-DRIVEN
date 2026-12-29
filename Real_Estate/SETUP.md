## Airbnb Guest Assistant

After importing the workflow into n8n, open **Configure Drive file** and enter the ID of a document your connected Google Drive account can read. Select your own credentials in the Drive, Sheets, OpenAI, Pinecone and other service nodes you use. Review the destination spreadsheet, Pinecone index, and HTTP endpoints before enabling the chat trigger. Run **Start file import** manually to load the document.

## Rental estimator acceptance example

Use synthetic comparables for a 100 m² apartment: monthly asking rents of EUR 900, EUR 1,000 and EUR 1,100 for three otherwise equivalent 100 m² properties. Supply the subject and these comparables to the estimator in an isolated test sheet and index. With equal weighting, a median-based estimate is EUR 1,000/month, or EUR 10/m²/month. Check the output for the currency, monthly period and area basis. This fixture is for testing and does not represent local market evidence.
