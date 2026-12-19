# GA6 Revenue Observatory Report

- **Assignment ID:** `f445e06938d2f04f8eac9ac6`
- **Task:** Daily revenue chart without a CSV (both weeks, `D01`–`D12`, whole dollars USD).
- **Format:** `report.json` follows `{"assignment":"<ID>","values":{"D01":12345,...}}`.

## Extraction Methodology

Values were extracted directly from the embedded base64 PNG digit images in the chart page opened from GA6 (not from `bucket` values, axis ticks, or bar heights). Each PNG is decoded strictly in pure Python with chunk CRC verification, 2-tone pixel enforcement, and exact matching against the 5×7 bitmap digit glyphs. Before publishing, `report.json` was verified against the saved original HTML using `verify_report_against_html(report_text, html)`.

## Extracted Values

| Date | Revenue (USD) |
| --- | ---: |
| D01 | 35129 |
| D02 | 40273 |
| D03 | 20921 |
| D04 | 65194 |
| D05 | 36689 |
| D06 | 84161 |
| D07 | 83150 |
| D08 | 57365 |
| D09 | 59797 |
| D10 | 78556 |
| D11 | 58905 |
| D12 | 81798 |
