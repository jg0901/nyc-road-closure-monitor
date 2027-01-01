# Run 20270101T185030Z — SUCCESS

- Dataset: NYC DOT Weekend Traffic Advisory
- Source URL: https://www.nyc.gov/html/dot/html/motorist/wkndtraf.shtml
- Source last updated (UTC): n/a
- Fetched at (UTC): 2027-01-01T18:50:30Z
- Rows fetched: 81  |  normalized: 81
- Log: logs/advisory/weekend/20270101T185030Z.log

## Changes vs 20261229T184714Z
| added | modified | unchanged | missing |
|---|---|---|---|
| 0 | 1 | 80 | 1 |

Fields changed:
- `description`: 1

### modified (showing 1 of 1)
- `e2b9a3fc5f344acd` {"description": {"from": null, "to": "This street will be closed from 8am to 6pm Saturday through February 28, 2027 for use of concrete pump."}}

### missing (showing 1 of 1)
- `e2b9a3fc5f344acd-2` {"page": "weekend", "kind": "closure", "section": "Bronx", "section_id": "bronx", "category": null, "name": "East 142nd Street between Wales Avenue and Southern Boulevard", "embargo": null, "updated": false, "streets": {}, "description": "This street will be closed from 8am to 6pm Saturday through February 28, 2027 for use of concrete pump.", "occurrence": 2}

## Quality
- key check ok: True  |  exact duplicate rows dropped: 0  |  key collisions (different content): 0  |  null-key rows: 0
- missing required: {}
- unparseable dates: {}
- absent configured fields: []

_Note: 'missing' means not present in this snapshot, not that the road reopened._
