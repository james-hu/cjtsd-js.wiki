## Introduction

Compact JSON Time Series Data (or CJTSD) is the data structure for exchanging time series data. It is designed to be compact so that it requires less space and can be processed really fast by code.

Below is an example:
```json
{
    "u": "s",
    "t": [1441000, 1441060, 1441120, 1441180],
    "d": [60, 60, 60, 60],
    "c": [10, 13, 8, 12],
    "s": [450, 234, 16, 408],
    "m": [1, 3, -9, 33],
    "x": [100, 23, 8, 35],
    "o": [{"name": "David", "age": 33}, null, {"name": null, "age": 0}, 25]
}
```
Here's another example:
```json
{
    "u": "s",
    "t": [1441000, 1441060, 1441120, 1441180],
    "n": [10, 13, 8, 12]
}
```

## Definition of fields

* `u` - unit of the time values. This field is optional. Valid values for this fields are:
 * `m` - minute. This is the default value if the unit is not specified.
 * `s` - second
 * `S` - millisecond
* `t` - array of numbers of minutes/seconds/milliseconds since local Epoch (1970-01-01T00:00.00Z in local time rather than in UTC). This field is mandatory. 
 * No null or undefined element is allowed in this array. 
* `d` - array of durations represented as number of minutes/seconds/milliseconds. This field is optional.
 * Null element is not allowed in this array. 
 * A value of -1 means its actual value should be considered as the same as the previous element. So that if there is a sequence of identical values that are greater than 99, you can replace them with -1s to save some space. The first element in this array cannot be -1. 
 * If the length of this array is shorter than the length of `t`, the value of the last element should be used for those missing elements. For example, if all the durations are the same, you can just populate an array that contains only one element.
* `c` - array of numbers normally represents something like the results of count(*). 
 * This field is optional. 
 * If it is present, its length must be the same as the length of `t`. 
 * Null or undefined elements are allowed in this array. 
* `s` - array of numbers normally represents something like the results of sum(*). 
 * This field is optional. 
 * If it is present, its length must be the same as the length of `t`. 
 * Null or undefined elements are allowed in this array. 
* `a` - array of numbers normally represents something like the results of avg(*). 
 * This field is optional. 
 * If it is present, its length must be the same as the length of `t`. 
 * Null or undefined elements are allowed in this array. 
* `m` - array of numbers normally represents something like the results of min(*). 
 * This field is optional. 
 * If it is present, its length must be the same as the length of `t`. 
 * Null or undefined elements are allowed in this array. 
* `x` - array of numbers normally represents something like the results of max(*). 
 * This field is optional. 
 * If this field is present, its length must be the same as the length of `t`.
 * Null or undefined elements are allowed in this array. 
* `n` - array of numbers that can represent anything. 
 * This field is optional and normally only exists if there is no `c`, `s`, `m`, and `x` fields. 
 * If this field is present, its length must be the same as the length of `t`.
 * Null or undefined elements are allowed in this array. 
* `o` - array of JSON objects. This field is optional. 
 * If this field is present, its length must be the same as the length of `t`.
 * Null or undefined elements are allowed in this array. 


## Time before Epoch

If the time is before Epoch, just use negative values for the `t` field. `d` field should always be non-negative.

## Time zone

Time zone information is not included in CJTSD. All the time values in CJTSD are relevant to an unspecified local time zone. If you need to specify the time zone, you need to pass such information by other means.

## Implementations

* Javascript - [cjtsd-js](https://github.com/james-hu/cjtsd-js)
* Java - [in jabb-core-java8](https://github.com/james-hu/jabb-core-java8/wiki/CJTSD-Java)
* C#/.Net - [CJTSD.Net](https://github.com/james-hu/cjtsd-net)