## HTML Forms

Rails provides great support for forms with its [form helpers](http://guides.rubyonrails.org/form_helpers.html), and gems such and [Simple Form](https://github.com/plataformatec/simple_form) and [Formtastic](https://github.com/justinfrench/formtastic) make this support even better. They provide great DSLs that not only DRY up HTML forms, but also great integration with validation errors.

Unfortunately, we lose all this goodness when we switch to using Angular. Or do we? Well... yes we do, but with some of the functionality that we provide, we get some of it back:

### CSRF Protection

Using 'raw' HTML forms in Angular (since we have no access to Rails' form helpers) does not play well with CSRF protection. Fortunately, the [ng-rails-csrf](https://github.com/xrd/ng-rails-csrf) gem comes to our rescue, by automatically adding the CSRF token to HTTP headers. All we do is include this gem.

### Integration With Server-Side Form Validation

A benefit of using something like Angular is that you can have snappy client-side form validation whenever possible, and save the time and effort needed for a server round-trip. However, client-side validation may not cover all cases, and even if it does, leads to code duplication.

