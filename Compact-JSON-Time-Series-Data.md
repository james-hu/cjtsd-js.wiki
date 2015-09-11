## Introduction

Compact JSON Time Series Data or in short CJTSD is the data structure for exchanging time series data. It is designed to be compact so that it consumes less space, and can be processed really fast by code.

Below is an example:
```json
{
    "u": "s"
    "t": [],
    "d": [],
    "c": [],
    "s": [],
    "m": [],
    "x": [],
    "a": [],
    "o": []
}
```
## Definition of fields

* `u` - unit of the time values. This field is optional. Valid values for this fields are:
** `m` - minute. This is the default value if not specified.
** `s` - second
** `S` - millisecond
* `t` - number of minutes/seconds/milliseconds since Epoch (1970-01-01T00:00.00Z). This field is mandatory.
* `d` - duration represented as number of minutes/seconds/milliseconds. This field is optional.
* `c` - count(*). This field is optional.
* `s` - sum(*). This field is optional.
* `m` - min(*). This field is optional.
* `x` - max(*). This field is optional.
* `a` - avg(*). This field is optional.
* `o` - any JSON object. This field is optional.

## Time before Epoch

If the time is before Epoch, just use negative values for the `t` field. `n` and `i` fields should always be non-negative.

## Time zone

Time zone information is not included in CJTSD. All the time values in CJTSD are relevant to an unspecified local time zone. If you need to specify the time zone, you need to pass such information by other means.
