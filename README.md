# GA6 Question 2: The chart without a CSV

This repository holds the extraction setup for the timed night-chart question (`q-night-chart-server`).

## Status
At the time of this run, the chart server was closed (`Failed to fetch` and `#q-night-chart-server-controls` hidden), so no chart data or assignment ID was available to extract.

## Expected Output Format
When an open window is active, `report.json` must contain:
```json
{
  "assignment": "YOUR-ID",
  "values": {
    "D01": 12345
  }
}
```
Along with `README.md` and `extract.txt` committed at the same commit SHA, and submitted via a commit permalink (not a branch link).
