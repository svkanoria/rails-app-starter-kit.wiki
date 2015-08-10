# jQuery DataTables

[jQuery DataTables](http://datatables.net/) is a great jQuery plugin for enhancing HTML tables. It is not only packed with features, but is also really well documented, and free to use under the MIT license. Data tables are a ubiquitous requirement in any admin console, and so are worth including out of the box.

We've not only provided the plugin as a standard feature, but also integrated it tightly with Angular as well as with Rails, to enable quick, declarative implementation of paging, sorting and filtering through any data in the database.

## Features We Provide
* [`datatable`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/directives/data_table.js) Angular directive for creating a responsive data table on screen
* [`DataTableAdapter`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/data_table_adapter.rb) Ruby class for doing the grunt work of parsing data table requests, assembling the results and formatting them for consumption by the data table. All you need to add is 1 line of code.
* Multi-row selection and custom bulk operations (these are not a part of vanilla jQuery Datatables)
* The ability to render Angular directives within data table cells
* Advanced multi-condition data filtering when combined with the [`query-builder`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/query_builder/directives/query_builder_directive.js) directive - itself a highly flexible utility

## Screenshot

![datatable screenshot](https://s3.amazonaws.com/rask-wiki/datatable-screenshot.jpg)

## Setup and Usage

Assuming that you already have a Rails model and controller, you would ideally need the data table functionality in the controller's index action and its corresponding Angular view (not Rails view; this is a single page application!). For the purposes of this discussion, let's say you have a User model and UsersController controller.

### Rails Code

1. In your Rails controller's index action, you need to do the following at a minimum:

        @users_adapter = DataTableAdapter.new(User, params)
        
        respond_with @users_adapter

   Thats it! Once you set up the view and point the data table to this endpoint, the controller will automatically parse the data table request and assemble the results. 

2. You then need to render out the result JSON for consumption by the data table, which you can do in the controller's corresponding index.json.jbuilder view (OK so there is a bit of a Rails view, but only to render the JSON!) as follows:

        json.draw @users_adapter.draw
        json.recordsTotal @users_adapter.records_total
        json.recordsFiltered @users_adapter.records_filtered
    
        json.data do
          json.array! @users_adapter.data do |user|
            json.(user, :id, :email, :created_at, :confirmed_at)
            json.DT_RowId user.id
          end
        end

   Note the DT_RowId attribute - this is important. The other fields (id, email, created, confirmed_at) will of course be as per the requirements of your data table.

### Angular Code