# Mango Config Data

Mango runtime configuration data, loaded by Mango services through public `raw.githubusercontent.com` URLs.

## Calendar data

Path convention:

```text
calendar/{calendarCode}/{year}.json
```

Calendar JSON format:

```json
{
  "schemaVersion": 1,
  "calendarCode": "CN_STANDARD",
  "year": 2027,
  "items": [
    {
      "date": "2027-01-01",
      "dayType": "LEGAL_HOLIDAY",
      "dayName": "元旦",
      "source": "国务院办公厅",
      "remark": "2027 年部分节假日安排"
    }
  ]
}
```

`items` only needs to list dates that override the default Monday-Friday workday / weekend restday rule (legal holidays, adjusted workdays, company closure dates, etc.). `dayType` values: `WORKDAY`, `RESTDAY`, `LEGAL_HOLIDAY`, `ADJUSTED_WORKDAY`, `TEMP_CLOSED_DAY`, `TEMP_OPEN_DAY`.

Available data:

- `calendar/CN_STANDARD/2027.json`: 2027 China standard work calendar (34 statutory holiday/adjusted-workday overrides).
