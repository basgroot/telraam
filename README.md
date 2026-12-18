# Telraam API client in JavaScript

This demo requests up to 90 days of daily traffic data for a street and converts it to CSV format for further processing.

Required input: a location id (the last part of the URL, for example https://telraam.net/en/location/9000007629).
No API key is needed: the PHP proxy in `telraam-proxy/` calls the internal telraam.net endpoint
`https://telraam.net/api/measurements-day-barchart/segments/{id}/{start}/{end}`, which the telraam.net website uses for its daily bar chart.
The proxy is needed to avoid CORS errors.

Note: this endpoint is not part of the official, documented Telraam API, so it may change without notice.
The official Telraam API v1 is end-of-life on 1 June 2027; this project does not use it.

Documentation (official API v2):
- https://telraam-api.net/
- https://faq.telraam.net/en/api-v2
