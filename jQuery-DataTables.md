# jQuery DataTables

[jQuery DataTables](http://datatables.net/) is a great jQuery plugin for enhancing HTML tables. It is not only packed with features, but is also really well documented, and free to use under the MIT license. Data tables are a ubiquitous requirement in any admin console, and so are worth including out of the box.

We've not only provided the plugin as a standard feature, but also integrated it tightly with Angular as well as the backend, to enable quick, declarative implementation of paging, sorting and filtering through any data in the database.

## Features We Provide
* [`datatable`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/directives/data_table.js) Angular directive for creating a responsive data table on screen
* [`DataTableAdapter`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/data_table_adapter.rb) Ruby class for doing the grunt work of parsing data table requests, assembling the results and formatting them for consumption by the data table. All you need to add is 1 line of code.
* Multi-row selection and custom bulk operations (these are not a part of vanilla jQuery Datatables)
* The ability to render Angular directives within data table cells
* Advanced multi-condition data filtering when combined with the [`query-builder`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/query_builder/directives/query_builder_directive.js) directive - itself a highly flexible utility

## Screenshot

![datatable screenshot](https://s3.amazonaws.com/rask-wiki/datatable-screenshot.jpg)