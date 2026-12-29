# Manufacturing OEE Calculator

Estimate overall equipment effectiveness for one machine, one product and one shift. See how much scheduled production time went to stops, reduced speed and rejected units. All calculations run locally. No installation, account or network connection is needed.

## Run

Download and open index.html in a modern browser. Edit the sample numbers or choose Clear inputs. Export CSV before closing the page to keep a record. The calculator does not save shift history.

## Worked example

An eight-hour shift includes 30 minutes of excluded breaks and 45 minutes of downtime during scheduled production. The machine produces 720 units at an ideal cycle of 30 seconds per unit. Of these, 18 fail first-pass inspection.

| Measure | Calculation | Result |
|---|---|---|
| Availability | 405 running minutes / 450 planned minutes | 90% |
| Performance | 720 × 30 seconds / (405 × 60 seconds) | 88.89% |
| Quality | 702 good units / 720 total units | 97.5% |
| OEE | 351 fully productive minutes / 450 planned minutes | 78% |

The 99 lost minutes include 45 minutes stopped, 45 minutes of speed loss and 9 equivalent minutes of rejects. Do not double-count stops as breaks. Run separate calculations for products with different ideal cycles.

CSV ratios are fractions. Format them as percentages in a spreadsheet. Time fields use minutes except ideal_sec_per_unit. Undefined ratios are blank. Zero production gives zero OEE. Performance above 100% prompts a data check.

## Development

Run `node test.js` with Node.js to verify the embedded calculation function. No dependencies are required. For bug reports, include synthetic inputs, expected results and observed results. Keep confidential production data private.

## License

MIT
