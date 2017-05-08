# Data Guidelines
query-overview is initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV).
The chart requires a data set with one record per query with a form column, a field column, and a status column whose names can be customized as long as the data structure is as expected. 

## Default Chart
The following columns are expected in a data file used to create an instance of query-overview.
A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0013-query-overview/).

### Data Specification
| Settings Variable     | Description       | Default           | Required? |
|:----------------------|:------------------|:------------------|:----------|
| form_col              | Form short name   | form              | Y         |
| formDescription_col   | Form description  | formDescription   |           |
| field_col             | Field short name  | field             | Y         |
| fieldDescription_col  | Field description | fieldDescription  |           |
| status_col            | query status      | status            | Y         |

### Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `queryOverview('body', {}).init(data)`.

## Customized Chart with Additional Groupings and Filters
The following data specs and chart settings can be used to create a chart with several custom groupings and filters, including site, visit, and marking group.

### Data Specification
| Settings Variable     | Description       | Value             |
|:----------------------|:------------------|:------------------|
| form_col              | Form short name   | QDATASTR          |
| formDescription_col   | Form description  | QFORM             |
| field_col             | Field short name  | QVARNAME          |
| fieldDescription_col  | Field description | QVARDESC          |
| status_col            | Query status      | QSTATUS           |
| group                 | Visit             | AVISIT            |
| group                 | Site              | SITE              |
| filter                | Query open by     | QOPENBY           |
| detail                | Form short name   | QDATASTR          |
| detail                | Form description  | QFORM             |
| detail                | Field short name  | QVARNAME          |
| detail                | Field description | QVARDESC          |
| detail                | Query status      | QSTATUS           |
| detail                | Visit             | AVISIT            |
| detail                | Site              | SITE              |
| detail                | Query open by     | QOPENBY           |
| detail                | Subject ID        | SUBJID            |

### Settings Object
```
     var settings =
        {form_col            : 'QDATASTR'
        ,formDescription_col : 'QFORM   '
        ,field_col           : 'QVARNAME'
        ,fieldDescription_col: 'QVARDESC'
        ,status_col          : 'QSTATUS '
        ,groups: [
            {value_col: 'AVISIT', label: 'Visit'},
            {value_col: 'SITE', label: 'Site'}
        ]
        ,filters:
            {value_col: 'QOPENBY', label: 'Query open by'}
        ]
        ,details:
            {value_col: 'QDATASTR', label: 'Form short name'},
            {value_col: 'QFORM', label: 'Form description'},
            {value_col: 'QVARNAME', label: 'Field short name'},
            {value_col: 'QVARDESC', label: 'Field description'},
            {value_col: 'QSTATUS', label: 'Query status'},
            {value_col: 'AVISIT', label: 'Visit'},
            {value_col: 'SITE', label: 'Site'},
            {value_col: 'QOPENBY', label: 'Query open by'},
            {value_col: 'SUBJID', label: 'Subject ID'}
        ]};
```
