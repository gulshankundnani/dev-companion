# API, UI, end-to-end and performance testing

Use the project's existing tools first. Run against local or dev environments of the user's own app only.

## API testing
- Per endpoint: success (status, schema, key fields), validation errors (400 with messages), not found (404), unauthorised (401), forbidden for another user's or school's data (403/404), conflict or duplicate (409), and server errors not leaking stack traces.
- Check content type, paging and sorting, date and number formats, culture, and that idempotent calls stay idempotent.
- Tools: integration tests (`WebApplicationFactory` on ASP.NET Core; a test server or HttpClient against a dev site on MVC 5), `.http` files, `curl`, Postman collections if the project has them.
- MVC actions returning JSON for AJAX: same checks, plus the anti-forgery token on POST.

## UI testing
- Interactions: buttons, form validation messages (client and server), enable/disable states, dropdown cascades, popups and stacked modals (open, close, focus, scroll lock), keyboard and tab order.
- Check in the browser (built-in browser pane or Playwright): console errors, failed network calls, layout at phone and desktop widths.
- Selectors: stable IDs or `data-test` attributes, never positional XPath.

## End-to-end
- Only the critical user journeys (log in → collect fee → print receipt; mark attendance → report), each with its own seeded data and cleanup.
- Playwright (`npx playwright test`, or `Microsoft.Playwright` for .NET), headless in CI; trace or screenshots on failure.
- Waits: wait for elements or network idle, never fixed sleeps. Flaky test → fix the wait or the data, don't retry it blindly.

## Regression
- After a change: run the tests for the touched area, then smoke-test the journeys that share its code (`find` / LSP references show them).
- Every fixed bug gets a test that fails without the fix.

## Performance
- Measure before and after on the same data size: response time p50 and p95, SQL duration and reads (`SET STATISTICS IO, TIME ON`, the actual execution plan), page weight and scripts loaded.
- Load: a small ramp (e.g. 10 → 50 users) with k6, JMeter or `bombardier` on a dev server, with consent; watch error rate, p95, CPU, DB pool and locks.
- Typical findings: N+1 queries, missing indexes, large ViewState or JSON, synchronous I/O, unbounded result sets, no caching of reference data.
- Report numbers with the environment and data size; never compare dev results with production as if they were equal.
