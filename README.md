# PHANTOM — long-range GNSS-interference forecast record

**Hourly forecasts of GPS/GNSS interference 24, 72 or 168 hours ahead,
timestamped into Bitcoin, so anyone can check when each one existed.**

This record starts on 2026-12-15. Forecasts 3, 6 and 12 hours ahead are in
[phantom-forecast-record](https://github.com/saurabhdxt-labs/phantom-forecast-record)
and [phantom-record-mirror](https://github.com/saurabhdxt-labs/phantom-record-mirror).
This repository holds exact copies of the files in a private primary record.

## Status: on trial

These forecasts have **not yet been scored** on live data. They will be scored
once, on or after 2027-01-22, over the hours observed from 2026-12-16 to
2027-01-14, under rules written before the first forecast. The SHA-256 of those
rules is `413676945b6a66c271fccc57715713280e09d460b80471a70e75f4883de9ba3c`.

Read a high probability as interference that is likely to persist or return. It
is not a prediction of new outbreaks.

## What is here

| Path | Content |
|---|---|
| `reports/forecast/<date>/<HH>_h<horizon>.parquet` | One file per observation hour (UTC) and horizon (24, 72 or 168 hours). |
| `proofs/mirror/` | An OpenTimestamps proof for each forecast commit in this repository. |
| [`VERIFY.md`](VERIFY.md) | How to check the timing yourself. |

Each file has six columns: `h3_index`, `date`, `hour_observed`, `hour_target`,
`horizon_h` and `probability`. `date` is the day of the observation; the target
is `horizon_h` hours after the observed hour. Each row is the probability that
a cell about 5 km across experiences GNSS degradation in the target hour, cut
down to four decimals and never rounded up.

```python
import pandas as pd
df = pd.read_parquet("reports/forecast/<date>/<HH>_h24.parquet")
alerts = df[df.probability >= 0.7]
```

## Rules of the record

- **Late does not count.** A file committed at or after the hour it covers is
  not a forecast of that hour.
- **Gaps are real.** A missing hour is not filled in by a re-run.
- **Forecast files are final.** Documents may be reworded, and a pending
  timestamp proof is updated in place once Bitcoin confirms it.
- **Misses stay in.**

Questions or evaluation: **saurabh@saurabhdxt.com**

*All rights reserved. The record is published for verification; the
forecasting method is proprietary.*
