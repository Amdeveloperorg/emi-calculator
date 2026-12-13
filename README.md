# Loan EMI Calculator India

A free, standalone browser-based EMI calculator developed by **Am Developer**. Estimate monthly instalments, total interest and repayment in INR, and export a monthly amortization schedule.

**Website:** [Open EMI Calculator](https://amdeveloper.site/projects/emi-calculator.html) (available after website deployment).

## Features

- Fixed-rate, reducing-balance EMI calculation, including zero-interest loans.
- Tenure in months or whole years (1–1200 months).
- Principal and interest breakdown, monthly schedule and CSV export.
- Indian currency formatting, input validation and responsive layout.
- No dependencies, account, API or backend. Loan values stay in the browser. The brand image is loaded from Am Developer’s website.
- Canonical URL, social metadata and WebApplication structured data.

## Run locally

Download `emi-calculator.html` and open it in a modern browser with JavaScript enabled. Enter loan amount, annual interest rate and tenure, then select **Calculate EMI**. Expand the monthly repayment schedule to download CSV.

## Calculation

`EMI = P × r / (1 − (1 + r)^(-n))`, with `r = annual percentage / 1200` and `n` equal to months. If the interest rate is zero, EMI equals `P / n`. Calculations use floating-point precision; displayed and exported values are rounded to two decimals and individual rows may differ by a few paise when summed.

## Tests

Run `node --test tests/emi.test.cjs` with Node.js 18 or newer. The tests extract the calculation function from the standalone HTML page. No npm install is needed.

## Deployment

Upload `emi-calculator.html` to your web server's `projects/` directory. No index page is required.

## Disclaimer

For informational estimates only. Actual loan payments may differ due to fees, changing rates, lender rounding and dates. Not a loan offer or financial advice.

## License

MIT — see [LICENSE](LICENSE). Am Developer branding is not granted under the code license.
