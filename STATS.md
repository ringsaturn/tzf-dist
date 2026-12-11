# Build Statistics

**Version:** 2026f-fix1
**Build date:** 2026-12-11T07:25:31Z

## Output Files

| File | Size | MD5 |
|------|------|-----|
| `lite.tzb` | 3.4 MB | `36ea2b3ebbf730ca935c5e4a53f191b9` |
| `lite.tzm` | 8.6 MB | `8990f7be38aed923678e9aa57b10ad57` |
| `full.tzb` | 13.5 MB | `b9fb81f8056adb108c6ccc7d2c77b1ec` |

## Pipeline: `full.tzb` (dedup + compress on full precision)

### `deduplicatetzpb`

```
go: downloading github.com/ringsaturn/orb v0.15.0
go: downloading github.com/tidwall/rtree v1.11.1
go: downloading github.com/tidwall/geoindex v1.7.0
input:  timezones=444 polygons=1356 holes=792 points=8296476 bytes=122372575
output: shared_edges=2513 shared_points=4095684 inline_segs=191 edge_ref_segs=5029 bytes=61336047
reduction: bytes=49.88%
dedup_rate: 96.34% of segments reference shared edges
```

### `compresstopotzpb`

```
input:  bytes=61336047
output: bytes=15105701
reduction: bytes=75.37%
```

### `topo2embed -profile e`

```
../tzf-dist/full.tzb
```

## Pipeline: `lite.tzb` (topology-aware simplify + dedup + compress + preindex)

### `reducetzpb -topology=true`

```
mode: topology
epsilon: 0.001000
dataset_before: timezones=444 polygons=1356 holes=792 points=8296476 bytes=122372568
dataset_after:  timezones=444 polygons=1356 holes=792 points=966460 bytes=14266892
dataset_reduction: points=88.35% bytes=88.34%
topology_rings: total=2148 no_fixed=1527 one_fixed=4 multi_fixed=613 fallback=54 hole_escape=0 resimplified=37
topology_points: input=8293004 snapped_inserted=221 fallback_points=8736 fixed_vertices=3666 touch_vertices=0 chords_rejected=550
topology_segments: total=5189 shared=5012(96.59%) skipped_short=392(7.55%) skipped_small=127(2.45%) cache_hits=2505 cache_misses=2507 cache_hit_rate=49.98%
topology_segment_points: input=8298181 output=959267 reduction=88.44%
topology_segment_length_buckets: le10=991 le25=376 le50=378 le100=497 gt100=2947
```

### `deduplicatetzpb`

```
input:  timezones=444 polygons=1356 holes=792 points=966460 bytes=14266899
output: shared_edges=2506 shared_points=478159 inline_segs=165 edge_ref_segs=5016 bytes=7371171
reduction: bytes=48.33%
dedup_rate: 96.82% of segments reference shared edges
```

### `compresstopotzpb`

```
input:  bytes=7371171
output: bytes=3587849
reduction: bytes=51.33%
```

### `preindextzpb`

```
go: downloading golang.org/x/sync v0.25.0
input:  timezones=444 bytes=14266899
params: idxZoom=13 aggZoom=3 maxZoomLevelToKeep=10 layerDrop=2
output: total_keys=87665 bytes=2087591
```

### `topo2embed -profile e -preindex`

```
../tzf-dist/lite.tzb
```

## Pipeline: `lite.tzm` (memory-image transcode of lite.tzb)

### `tzb2tzm`

```
../tzf-dist/lite.tzm
```

## Coverage (regions no polygon covers, regions several cover)

### `checkcoverage lite.tzb`

```
coverage: edges=964240 unpaired=13092 gaps=0 (0 m²) overlaps=47 (1.67622e+12 m²)
gaps: 0 regions, 0 m²
overlaps: 47 regions in 32 zone sets, 1.67622e+06 km²
  1.62931e+06 km² in 1 regions, largest at 82.6847665,40.4981710: Asia/Shanghai + Asia/Urumqi
  23320.6 km² in 2 regions, largest at 24.0293657,9.1351665: Africa/Juba + Africa/Khartoum
  12449.4 km² in 1 regions, largest at 41.3819360,42.8391556: Asia/Tbilisi + Europe/Moscow
  4745.82 km² in 1 regions, largest at 35.5114061,32.0040290: Asia/Hebron + Asia/Jerusalem
  1947.99 km² in 2 regions, largest at -132.8353797,54.5412364: America/Sitka + America/Vancouver
  … 27 more
```

### `checkcoverage full.tzb`

```
coverage: edges=8288328 unpaired=108656 gaps=0 (0 m²) overlaps=47 (1.67623e+12 m²)
gaps: 0 regions, 0 m²
overlaps: 47 regions in 32 zone sets, 1.67623e+06 km²
  1.62931e+06 km² in 1 regions, largest at 82.8456778,40.6769351: Asia/Shanghai + Asia/Urumqi
  23321.4 km² in 2 regions, largest at 23.9925988,9.1332906: Africa/Juba + Africa/Khartoum
  12454.9 km² in 1 regions, largest at 41.2087724,42.9508692: Asia/Tbilisi + Europe/Moscow
  4746.2 km² in 1 regions, largest at 35.5151283,32.0081743: Asia/Hebron + Asia/Jerusalem
  1952.85 km² in 2 regions, largest at -131.4254156,54.6214719: America/Sitka + America/Vancouver
  … 27 more
```

