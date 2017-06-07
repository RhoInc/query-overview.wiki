# Data Guidelines
query-overview is initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV).
The chart requires a data set with one record per query with a form column, a field column, and a status column whose names can be customized as long as the data structure is as expected. 

## Default Chart
The following columns are expected in a data file used to create an instance of query-overview.
A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0013-query-overview/).

### Data Specification
| Settings Variable     | Description       | Default           | Required? |
|:----------------------|:------------------|:------------------|:----------|
| form_col              | Form short name   | Datastr           | Y         |
| formDescription_col   | Form description  | Form              |           |
| field_col             | Field short name  | Field Name        | Y         |
| fieldDescription_col  | Field description | Field             |           |
| status_col            | Query status      | Query Status      | Y         |
| site_col              | Site              | Site Name         | Y         |

### Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `queryOverview('body', {}).init(data)`.

## Customized Chart with Additional Groupings and Filters
The following data specs and chart settings can be used to create a chart with several custom groupings and filters, including site, visit, and marking group.

### Data Specification
| Settings Variable     | Description       | Value                          |
|:----------------------|:------------------|:-------------------------------|
| form_col              | Form short name   | Datastr                        |
| formDescription_col   | Form description  | Form                           |
| field_col             | Field short name  | Field Name                     |
| fieldDescription_col  | Field description | Field                          |
| status_col            | Query status      | Query Status                   |
| filter                | Visit             | Visit/Folder                   |
| filter                | Marking group     | Query Opened By: Marking Group |

### Settings Object
```
     var settings =
        {form_col            : 'Datastr'
        ,formDescription_col : 'Form'
        ,field_col           : 'Field Name'
        ,fieldDescription_col: 'Field'
        ,status_col          : 'Query Status'
        ,filters:
            {value_col: 'Visit/Folder', label: 'Visit'},
            {value_col: 'Query Opened By: Marking Group', label: 'Marking Group'}
        ]};
```
