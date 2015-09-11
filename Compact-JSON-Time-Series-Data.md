## Introduction

Compact JSON Time Series Data or in short CJTSD is the data structure for exchanging time series data. It is designed to be compact so that it consumes less space, and can be processed really fast by code.

Below is an example:
```json
{
    t: [],
    n: [],
    i: [],
    d: [],
    c: [],
    s: [],
    m: [],
    x: [],
    a: [],
    o: []
}
```
## Definition of fields

* t - number of minutes since 

## Time before Epoch

If the time is before Epoch, just use negative values for the `t` field. `n` and `i` fields should always be non-negative.

## Time zone

Time zone information is not included in CJTSD. All the time values in CJTSD are relevant to an unspecified local time zone. If you need to specify the time zone, you need to pass such information by other means.
