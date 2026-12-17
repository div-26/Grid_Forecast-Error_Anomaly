### Missing Forecast Values

* The original SMARD forecast CSV contains 96 consecutive intervals with unavailable measurements on 31 January 2020. Both `grid load [MWh] Original resolutions` and `Residual load [MWh] Original resolutions` contain `-` for these intervals.

* During numeric conversion, these placeholders are converted to `NaN` using `errors="coerce"`. They are retained as missing values rather than replaced with zero or interpolated. These intervals will be excluded from analyses requiring the corresponding forecast measurements.

### Duplicate dates
* Germany dataset contains 32 duplicate timestamps (4 x 15 min interval each year), due to DST time shifting.
* They are left as-it-is because they contain legitimate electricity data.
See: [SMARD Guidelines on DST handling](https://www.smard.de/en/switch-to-summer-time-on-smard-216450)

**Created additional timezone-aware timestamp columns to maintain a chronological timeline**

### Chronological Order of Data
* Forecast data starts on 30th of December 2018, while actual data starts on 31st.
* Removed first 96 rows (1 day of data) from the forecast dataset.