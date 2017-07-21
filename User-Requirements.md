# User Requirements

## Group by Drop-down
This drop-down menu is used to filter the data by a selected group. One group by variable can be selected at a time. The default group variable is set to Form, but the default can be adjusted to any group upon the project team's request. Selecting a group will display the study's query data by that group.

### Y-Axis Label Filter
In addition to the group by filter above, a user can also opt to group by form and then subset by field. To use, this functionality, set the Group by filter to Form and click on a form name on the y-axis to view the field data within that form. To reset the chart, users can opt to Group by another variable, refresh the page, or click the Reset chart button.

## Form Filter
This drop-down menu is used to filter the data by a selected form. The default is set to show all forms in the data set, but the default value can be adjusted to any form upon the project team's request. Users can select any form included in the data.  Selecting a form will display the query data associated with that form.

## Marking Group Filter
This drop-down menu is used to filter the data by marking group, or the group who opened the query. The default setting is configured to show all marking groups, but the default can be adjusted to any marking group upon the project team's request. The marking groups included come from the groups represented in the data. Selecting a marking group will display the query data associated with that group.

## Visit Filter
This menu displays a listing of the  visits captured in the data set. The default visit is set to show all visits in the data set, but the default value can be adjusted to any visit upon the project team's request. Users can select any visit included in the data.  Selecting a visit will display the query data associated with that visit.

## Status Filter
This menu displays a listing of the  statuses in the data set. Users can select one or more at a time to filter the data by that status. The current query statuses captured are Answered, Cancelled, Closed, and Open. The default is to display all query statuses. 

## Site Filter
This drop-down menu is used to filter the data by site. The default site is set to show all sites in the data set, but the default can be adjusted to any site upon the project team's request. Users can select any site included in the data. Selecting a site will display the query data associated with that site.

## Toggle Between Bar Arrangement
This toggle option allows the user to view the query data by a stacked or grouped bar chart. Selecting to view the bar chart in a stacked arrangement presents the number of total queries in a particular group by category. Selecting to view the bar chart in a grouped arrangement presents the group data side-by-side. The chart defaults to display the query data using the stacked bar arrangement.

## Show first N groups
This toggle option allows the user to view a selected number of query data groups. Users can opt to show only the first 10, first 25, or all of the groups in the data set. Selecting the option to show the first 10 groups will show data for the 10 groups that have the most data associated with them. Selecting the option to show the first 25 groups will show data for the 25 groups that have the most data associated with them. Selecting the option to show all groups will show every group that is represented in the data. The chart defaults to display the first 10 groups.

## Alphabetize
The chart includes the option to alphabetize the query data. This feature can be accessed by clicking the box underneath the Alphabetical? text located above the chart. To return to the pre-sorted view, the user can uncheck the box by clicking in it again. The box is not checked by default, so the data will not be alphabetized when the chart is rendered.

## Filter using Legend
In addition to the query status filter, users can filter the data by query status using the query status legend. This feature can be employed by clicking on a colored box or the query status description next to it. Upon clicking, the data will filter to show only that query status and the status filter above the chart will also reflect this action. To reset the data, click on all of the statuses or the Reset chart button to view all of the data again.

## Hover 
By moving a mouse cursor over a bar in the chart, users can display metadata for each bar. Hovering the cursor over a particular bar will display the status and number of queries represented  in that bar's range. Users can also hover over a form or field label on the y-axis to show the full name of that form or field.

## Linked Table
Clicking a bar will open a table underneath the chart that contains a detailed listing of query records. This linked table contains the query's form, field, status, marking group, site, related participant ID, visit, date of query, query text, form description, and field description. When the table appears, the selected bar will display a bold black line inside of that bar. When a user clicks the Clear Listing box located above the table, the black line disappears along with the detailed table.

## Reset Button
The Reset chart button on the top-right of the chart can be pressed at any time to reset the chart to its default settings. Selecting this button will remove all user manipulations, so it is intended to be used only when the user wants to refresh the settings on the entire chart.

## Download the data
By entering the following settings {"exportData":true}, users can download the data as a CSV. The CSV file will contain all of the data if no filters have been utilized. If filters have been used, the CSV file will contain the resulting data. The CSV download will be named queries.csv.
