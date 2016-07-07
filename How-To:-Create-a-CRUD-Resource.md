1. Run:

        rails g resource Widget (substitute Widget with resource name)

   OR

        rails g model Widget
        rails g controller Widgets

1. Edit the [/config/routes.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/config/routes.rb) file
1. Write some model unit tests. For reference see:
   * [/spec/models/post_spec.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/spec/models/post_spec.rb)
   * [/spec/factories/posts.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/spec/factories/posts.rb)
1. Write some model functionality
1. Create an authorization policy. For reference see [/app/policies/post_policy.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/policies/post_policy.rb).
1. Write some controller unit tests. For reference see [/spec/controllers/posts_controller_spec.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/spec/controllers/posts_controller_spec.rb).
1. Write some authorization policy tests. For reference see [/spec/policies/post_policy_spec.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/spec/policies/post_policy_spec.rb).
1. Write some controller functionality
1. Write the server views (which basically render out responses as JSON). For reference, see [/app/views/posts/index.json.jbuilder]. [JBuilder](https://github.com/rails/jbuilder) comes bundled with Rails, and is a much better way to create JSON, compared to the `as_json` method.
1. Create an Angular resource to communicate with the controller. See [/app/assets/javascripts/client/angular/services/post.js](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/services/post.js).
1. Create an Angular controller that uses the resource. For reference see [/app/assets/javascripts/client/angular/controllers/posts_ctrl.js](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/controllers/posts_ctrl.js).
1. Write some Angular controller unit tests. For reference see [/app/spec/javascripts/client/controllers/home_ctrl_spec.js](https://github.com/svkanoria/rails-app-starter-kit/blob/master/spec/javascripts/client/controllers/home_ctrl_spec.js).
1. Create an Angular view (template). For reference see [/app/assets/javascripts/templates/client/controllers/posts/index.html](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/client/controllers/posts/index.html).
1. Update the [/app/assets/javascripts/client/angular/routes.js](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/routes.js) file
1. Create any directives that may be required for the view
1. Write some directive unit tests