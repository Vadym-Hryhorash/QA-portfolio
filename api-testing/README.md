# REST API testing — Lab Books API

Testing a training REST API (books and orders) against its contract.

## Results

- 15 test cases (equivalence classes and boundary values)
- Postman collection: 37 requests, 143 assertions (authorization, CRUD chain, negative and security checks)
- Data-driven run: 10 iterations from a CSV file
- 10 defects found, 3 of them described in detailed bug reports, for example:
  - `PATCH` on an order works without a token (critical)
  - `GET /orders` shows another client's orders (critical)
  - `type=fiction` returns non-fiction books (high)

Failed assertions in the reports (21 in the main run) come from the API's behaviour that was analysed in the lab report.

## Files

- `postman/` — collection, data-driven collection, environment, CSV data
- `reports/` — Newman HTML reports and the lab report with test cases and bug reports (PDF, in Ukrainian)

Download the HTML reports and open them in a browser; GitHub shows only their source code.

## How to run

The API under test is a local training server provided for the course. It is not included here. The tests expect it at `http://localhost:5050`.

```bash
npm install -g newman newman-reporter-htmlextra
cd postman
newman run Hryhorash_VAR3_collection.json -e Hryhorash_VAR3_environment.json -r cli,htmlextra --reporter-htmlextra-export report.html
newman run Hryhorash_VAR3_ddt.json -e Hryhorash_VAR3_environment.json -d Hryhorash_VAR3_data.csv -r cli,htmlextra --reporter-htmlextra-export report-ddt.html
```
