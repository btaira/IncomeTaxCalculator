# Income Tax for Dummies

An interactive, hand-drawn-style income tax explainer for **California residents**. Enter your own numbers, pick tax year **2026 or 2027**, and see your federal and California income tax, the rate on your next dollar, and how different investments compare after tax.

**🔗 [Open the live page](https://btaira.github.io/IncomeTaxCalculator/)**

![Income Tax for Dummies, filled in with made-up example numbers](images/calculator-screenshot.png)

*The numbers in the screenshot are a made-up example. The page starts blank.*

## What it does

- **Tax year switch**: 2026 or 2027. For 2027 you can set an assumed California indexing rate.
- **Filing statuses**: married filing jointly, single, head of household.
- **Income types**: wages, RSUs, dividends, REIT dividends, interest, Treasury interest, rental income, short- and long-term gains, IRA withdrawals, Roth conversions and more.
- **Your tax snapshot**: total modeled tax, average rate, and the tax on your next dollar of each income type.
- **Stacking chart**: which of your gains and qualified dividends land in the 0%, 15% and 20% federal bands.
- **CA muni comparison**: after-tax income and taxable-equivalent yield, solved on the full dollar amount.
- **Tax bridge**: a line-by-line walk from gross income to the modeled total.
- **Reference panels**: brackets, combined marginal rates, rates by investment type, and muni basics.

Works on desktop and mobile, in light and dark mode.

## What is and isn't modeled

| Included | Not included |
|---|---|
| Federal income tax, including 0/15/20% rates on gains and qualified dividends | Social Security, regular Medicare and CA SDI payroll taxes |
| 3.8% Net Investment Income Tax | Tax credits, including CA exemption credits |
| 0.9% Additional Medicare Tax | Alternative Minimum Tax |
| California income tax, including the 1% surcharge over $1 million | Itemized deductions and the SALT cap (you can type in your own deduction total) |
| Simplified §199A deduction on REIT dividends | Loss limits, carryovers and depreciation recapture |

## Where the figures come from

Last checked **December 26, 2026**.

| Figures | Status | Source |
|---|---|---|
| Federal 2026 | Final | [IRS Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) |
| Federal 2027 | Final | [IRS Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) |
| California 2026 brackets | Published | [FTB 2026 tax rate schedules](https://www.ftb.ca.gov/forms/2026/2026-540-tax-rate-schedules.pdf) |
| California 2026 standard deduction | Published | [FTB Tax News, October 2026](https://www.ftb.ca.gov/about-ftb/newsroom/tax-news/2026/10.html) |
| California 2027 | **Projected** | 2026 schedule plus your indexing assumption. FTB has not published 2027 figures. |
| Fund yields and fees (CMF, CATF) | Dated snapshots | Linked in panel 9 of the page |
| PIMCO PCTTX expense ratio | Unverified | Marked as unverified on the page |

## Privacy

Your numbers stay in your browser (`localStorage`) and are not sent anywhere. The page loads its fonts from Google Fonts, and falls back to system fonts if they are unavailable.

## Run it locally

```bash
git clone https://github.com/btaira/IncomeTaxCalculator.git
cd IncomeTaxCalculator
```

Then open `index.html` in a browser. There is nothing to install or build.

## Files

```
IncomeTaxCalculator/
├── index.html           # The whole page: layout, tax tables and calculations
├── tax-breakdown.html   # Redirect from the old address
├── images/
│   └── calculator-screenshot.png
└── README.md
```

## Adding a tax year

All tax tables are in the `YEARS` object in `index.html`. Add one entry per year; the year switch picks it up. When FTB publishes 2027 figures, give 2027 its own California table and set `caProjected` to `false`.

## Disclaimer

An educational planning model, not tax-return software or tax advice. Check your situation with a tax professional, the [IRS](https://www.irs.gov/) and the [FTB](https://www.ftb.ca.gov/).

## License and contributing

Open source and available for personal and educational use. Issues and pull requests are welcome.

## Versions

The row at the top of the page shows the version, when the tax figures were last checked, what is still projected, and the next refresh. Its text is in `index.html`, so an old cached script cannot leave it empty. Update the version there and in the footer on every change.

- **Minor (v1.0 → v1.1):** a content refresh, a fix, or a small change.
- **Major (v1.x → v2.0):** a redesign, or a section added or removed.

The [commit history](https://github.com/btaira/IncomeTaxCalculator/commits/main/) is the changelog: one commit per version, titled `v1.1: what changed`. The header links to all sites and to this repository, and its Light / Dark / Auto choice is shared by every btaira.github.io page.
