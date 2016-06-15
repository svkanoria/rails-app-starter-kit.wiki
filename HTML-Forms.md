## HTML Forms

Rails provides great support for forms with its [form helpers](http://guides.rubyonrails.org/form_helpers.html), and gems such and [Simple Form](https://github.com/plataformatec/simple_form) and [Formtastic](https://github.com/justinfrench/formtastic) make this support even better. They provide great DSLs that not only DRY up HTML forms, but also great integration with validation errors.

Unfortunately, we lose all this goodness when we switch to using Angular. Or do we? Well... yes we do, but with some of the functionality that we provide, we get some of it back:

### DRYing Up Forms

We provide a set of simple directives to DRY up HTML forms, somewhat in the style of Simple Form or Formtastic. These directives can be found in the [FormBuilder](https://github.com/svkanoria/rails-app-starter-kit/tree/master/app/assets/javascripts/shared/angular/modules/form_builder) Angular module. 

Their documentation sheds some light on how they work, and how they work together, but the easier way to learn how to use them is through some examples. In order of usage complexity, see the Angular views for:
* [Editing a post](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/client/controllers/posts/_form.html)
* [Editing a user](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/admin/controllers/users/edit.html)
* [Creating a new user](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/admin/controllers/users/new.html)

See also their corresponding Angular controllers. These supply the above views with the data they need. Look for  the actions in the brackets alongside:
* [PostsCtrl](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/controllers/posts_ctrl.js) (`actionEdit`, `actionUpdate`)
* [UsersCtrl](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/admin/angular/controllers/users_ctrl.js) (`actionEdit`, `actionUpdate`, `actionNew`, `actionCreate`)

### CSRF Protection

Using 'raw' HTML forms in Angular (since we have no access to Rails' form helpers) does not play well with CSRF protection. Fortunately, the [ng-rails-csrf](https://github.com/xrd/ng-rails-csrf) gem comes to our rescue, by automatically adding the CSRF token to HTTP headers. All we do is include this gem.

### Integration With Server Side Form Validation

A benefit of using something like Angular is that you can have snappy client side form validation whenever possible, and save the time and effort needed for a server round-trip. However, client side validation may not cover all cases, and even if it does, leads to code duplication.

We provide a very simple way for Angular forms to integrate with server side validation, such as adding the `ng-invalid` classes, and displaying the errors returned from the server, for the affected form fields.

_Note: We could have used Angular's built-in `ng-messages` functionality, and eventually we will get around to it. However, for now we have our own 'homegrown' implementation which is what it is._

This integration requires no change on the server side. It works via the [`fb-errors`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/form_builder/directives/fb_errors.js) directive, which can be used standalone, or together with the [`fb-field`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/form_builder/directives/fb_field.js) directive. Both these directives are part of the FormBuilder Angular module.

Their docs provide sufficient usage instructions. 

You can also see some actual usage by studying the views and controllers enumerated above.

### Confirming Navigation Away From a "Dirty" Form

A form is "dirty" if there are as yet unsaved fields. In such cases, it is good to warn the user if they try to navigate away to another page. This is easily done using the [`confirm-dirty-form`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/route_utils/directives/confirm_dirty_form.js) directive. Note that this directive actually lives in the [RouteUtils](https://github.com/svkanoria/rails-app-starter-kit/tree/master/app/assets/javascripts/shared/angular/modules/route_utils) Angular module, not in FormBuilder.

Its documentation provides sufficient usage instructions. 

You can also see some actual usage by studying the views and controllers enumerated above.