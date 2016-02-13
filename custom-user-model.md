If you have a model named something other than user, you can use authenticate with it, and all built-in features and generators will still function normally. Just tell authenticate about your alternate model class when you invoke the install generator.

For example, if you want to create a model named User::Profile, you can create the model and run it's migrations:

```sh
rails generate model User::Profile
rake db:migrate
```

Run the authenticate install generator, with the model flag. This will install the authenticate initializer, with `config.user_model` set to your model class, and will generate all database migrations for your model's table. Run the migrations after the install generator runs, like so:

```sh
rails generate authenticate:install --model User::Profile
rake db:migrate
```



As with any other authenticate install, if you wish to secure all of your application, add `before_action :require_authentication` to your `application_controller.rb` so that it looks like this:

```ruby
class ApplicationController < ActionController::Base
  include Authenticate::Controller
  before_action :require_authentication

  # ... other content
end
```

Authenticate's built-in routes for signup and user creation will use your User::Profile class. If you wish to dump a copy of authenticate's routes into your `config/routes.rb`, use the routes generator:

```sh
rails generate authenticate:routes
```

The routes dumped into your `config/routes.rb` will feature your model class.
