# Overview
The most straightforward way to customize query-overview is by using a configuration object whose properties describe the behavior and appearance of the chart.
Since query-overview is a Webcharts `chart` object, many default Webcharts settings are set in the [defaultSettings.js file](https://github.com/RhoInc/query-overview/blob/master/src/defaultSettings.js) as [described below](#Webcharts-Settings).
Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings. 

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added to query-overview to facilitate data mapping and other custom functionality.
These custom settings are described in detail below.
All defaults can be overwritten by users.

# config
`object`

an object whose properties describe the chart in its entirety, including axes, labels, marks to be drawn, etc.

## config.form_col
`string`

property/column in the `data` object containing the form short name

**default:** `'form'`

## config.formDescription_col
`string`

property/column in the `data` object containing the form description

**default:** `'formDescription'`

## config.field_col
`string`

property/column in the `data` object containing the field short name

**default:** `'field'`

## config.fieldDescription_col
`string`

property/column in the `data` object containing the field description

**default:** `'fieldDescription'`

## config.status_col
`string`

property/column in the `data` object containing the query status

**default:** `'status'`

## config.groups
`array`

array of objects defining additional groupings

**default:** `null`

### groups[].value_col
`string`

property/column in the `data` object on which to group, each value of which appears on the y-axis

### groups[].label
`string`

group label

## config.filters
`array`

array of objects defining additional data filters

**default:** `null`

### filters[].value_col
`string`

property/column in the `data` object on which to filter, each value of which appears as a selection in a dropdown

### filters[].label
`string`

filter label

## config.details
`array`

array of objects defining the columns in the query listing

**default:** `null`

### details[].value_col
`string`

property/column in the `data` object to print in the listing

### details[].label
`string`

listing column header

## config.cutoff
`number` or `string`

initial number of groups to display

**default:** `10` (other default options include `25` and `'All'`; user can specify a custom numbr of groups to display as well)

## config.alphabetize
`boolean`

group sort

**default:** `false` (`false` sorts the y-axis by descending prevalence)

## config.exportData
`boolean`

Added in v1.1. Add a "Download Current Query Data" button that exports query data (one record per query) for the current view when clicked.

**default:** `false`

# Webcharts settings
Many Webcharts appearance settings are set by default in the [defaultSettings.js file](https://github.com/RhoInc/query-overview/blob/master/src/defaultSettings.js).
Defaults are as follows, and can be overwritten by the user: 

```javascript
  x: {
    label: "# of Queries",
    behavior: "flex"
  },
  y: {
    type: "ordinal",
    column: "Form",
    sort: "total-descending"
  },
  marks: [
    {
      type: "bar",
      per: ["Form"],
      split: "Status",
      arrange: "stacked",
      summarizeX: "count",
      tooltip: "[Status] - $x queries"
    }
  ],
  color_by: "Status",
  color_dom: null, // set in syncSettings()
  legend: {
    location: "top",
    label: "Query Status",
    order: null // set in syncSettings()
  },
  range_band: 15,
  margin: { right: "50" } // room for count annotation
```