## 14/12/2026
- Loaded the data, converted types in appropriate formats (datetime, obj -> float)
- During obj -> float conversion: 
    1. The data was a mix of strings and numeric values.
    2. Converted all numeric values to string (to avoid string to float conversion affecting the numeric values)
    3. Then converted string to float.
- Actual data has 3 Nan values in the residual load column
- Forecasted data has 96 blanks (now Nan values). Since the data is at 15 min intervals, 96 = 1 day of data (31st Jan, 2020) is missing.

## 17/12/2026
- Performed missing value checks, duplicate handling, date_time handling and exported a final clean dataset.
- Duplicate check revealed that timestamps are repeated for the same dates (during DST time-shift) in autumn and spring each year. Confirmed by [SMARD Guidelines on DST handling](https://www.smard.de/en/switch-to-summer-time-on-smard-216450)
- Removed additional 96 rows in the forecast data, since it had no corresponding actual data and hence wasn't needed for out purposes.
- **Date Handling** was the major step: Added additional Berlin-Time and UTC columns to maintain a chronological timeline in the datetime column.
    1. Localized timestamps using tz_localize() with ambiguous='infer' and nonexistent='raise'
    2. Derived timezone-aware end timestamps using the 15-minute interval duration.
    3. All consecutive UTC start timestamps are 15 minutes apart and all observation intervals have a duration of 15 minutes.