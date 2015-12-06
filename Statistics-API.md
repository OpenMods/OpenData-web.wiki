OpenEye has very basic API for querying daily stats (collected for all reports).
Results are updated and generated in real time, even though it looks like collection of static files.

### Get allowed range of for other queries
```
http://openeye.openmods.info/counters/dimension/[dimension].[type]
```

### Query values of counter
Results in random order:
```
http://openeye.openmods.info/counters/[date]/[counter].[type]
```
Sorted results:
```
http://openeye.openmods.info/counters/[date]/[counter].[sort].[type]
```
**Note:** Use `total` as `[date]` to get sum over all dates.

### Parameters
```
[dimension]
dates
counters
```

```
[date]
anything returned by /counters/dimension/dates.*
```

```
[counter]
anything returned by `/counters/dimension/counters.*`
```

```
[sort]
`key_asc` or `ka`
`key_desc` or `kd`
`value_asc` or `va`
`value_desc` or `vd`
```

```
[type]
txt
json
csv
```

examples:

<http://openeye.openmods.info/counters/dimension/counters.txt>

<http://openeye.openmods.info/counters/total/runtime-forge.json>

<http://openeye.openmods.info/counters/2015-12-05/java.vd.txt>