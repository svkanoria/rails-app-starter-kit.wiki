# Removing Posts

We use posts (the model, controller and associated UI) to illustrate the tools and functionality this starter kit makes available to you. However, it is unlikely that you will use posts as-is in your application, in which case you will need to hide/disable it. Follow these steps:

1. Comment out `resources :posts` in [/config/routes.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/config/routes.rb)
1. Comment out `<li><a href="/#/posts">Posts</a></li>` in [app/views/layouts/_top_nav.html](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/views/layouts/_top_nav.html.erb) 
1. Comment out `<li><a href="/admin/#/posts">Posts</a></li>` in [app/views/layouts/admin/_top_nav.html](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/views/layouts/admin/_top_nav.html.erb)

Thats it!