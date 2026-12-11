## Evaluation result

- Source input: `../tzf-dist/combined-with-oceans.json`
- Candidate input: `../tzf-dist/combined-with-oceans.topology.compress.topo.gob`
- Source dataset version: `not encoded`
- Candidate dataset version: `2026f`
- Source points after topology normalization: `8295152`
- Candidate points: `966460`
- Point reduction: `88.349%`
- Unique source arcs: `481790`
- Changed arcs: `473265`
- Original unique boundary length: `1311964.097 km`
- Changed boundary length: `896754.492 km`
- Error strip area: `16539.544870 km2`
- Maximum single strip area: `636.860912 km2`
- Junction vertices inserted by shared-edge deduplication (dropped before arc matching): `0`, maximum offset from the baseline ring: `0.000 m`
- Runtime: `3m17.164s`

### Boundary displacement

| Metric | Distance |
|---|---:|
| Length-weighted p50 | 1.000 m |
| Length-weighted p95 | 65.800 m |
| Length-weighted p99 | 92.000 m |
| Length-weighted p99.9 | 106.500 m |
| Certified maximum | 111.538 m |
| Certification upper tolerance | +1.000 m |

Maximum location: `13.8291607, -4.4331002`, timezone pair: `Africa/Brazzaville` / `Africa/Kinshasa`.

| Threshold | Boundary length above threshold |
|---|---:|
| 10 m | 38.099080% |
| 50 m | 9.683457% |
| 100 m | 0.402946% |
| 500 m | 0.000000% |

### Error strip width

| Metric | Width |
|---|---:|
| Area-weighted p50 | 30.700 m |
| Area-weighted p95 | 520.400 m |
| Area-weighted p99 | 3837.500 m |
| Area-weighted p99.9 | 4668.300 m |

- Error area within 10 m of source boundary: `14.912385%`
- Error area within 50 m of source boundary: `74.819485%`
- Error area within 100 m of source boundary: `92.609662%`

### Largest timezone-pair error areas

| Timezone A | Timezone B | Area |
|---|---|---:|
| Africa/Algiers | Africa/Bamako | 650.814924 km2 |
| Asia/Tokyo | Etc/GMT-9 | 273.020168 km2 |
| Australia/Brisbane | Etc/GMT-10 | 246.360231 km2 |
| Etc/GMT-2 | Europe/Athens | 240.174403 km2 |
| Etc/GMT+10 | Pacific/Tahiti | 237.448614 km2 |
| Australia/Perth | Etc/GMT-8 | 187.784112 km2 |
| Asia/Shanghai | Etc/GMT-8 | 156.498804 km2 |
| America/Nome | Etc/GMT+11 | 152.695404 km2 |
| Etc/GMT-11 | Pacific/Majuro | 139.623076 km2 |
| Etc/GMT+9 | Pacific/Tahiti | 135.337091 km2 |
| America/Iqaluit | America/Toronto | 121.363376 km2 |
| Etc/GMT-11 | Pacific/Noumea | 118.178278 km2 |
| Etc/GMT-10 | Pacific/Chuuk | 116.629052 km2 |
| Etc/GMT-12 | Pacific/Auckland | 111.031976 km2 |
| America/Santiago | Etc/GMT+5 | 108.768766 km2 |
| America/New_York | Etc/GMT+5 | 108.576489 km2 |
| Etc/GMT | Europe/London | 107.996116 km2 |
| Asia/Kolkata | Etc/GMT-5 | 102.650020 km2 |
| America/Cambridge_Bay | America/Rankin_Inlet | 99.316964 km2 |
| Etc/GMT-1 | Europe/Rome | 90.519413 km2 |

