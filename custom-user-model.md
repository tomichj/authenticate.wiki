If you have a model named something other than user, you can use authenticate with it, and all built-in features and generators will still function normally. Just tell authenticate about your alternate model class when you invoke the install generator. Example:

Create a model named User::Profile and run it's migrations:

```sh
rails generate model User::Profile
rake db:migrate
```

Run the authenticate install generator, with the model flag, and then run it's migrations:
```sh
rails generate authenticate:install --model User::Profile
rake db:migrate
```

If you wish to secure all of your application, add `before_action :require_authentication` to your `application_controller.rb` so that it looks like this:

```ruby
class ApplicationController < ActionController::Base
  include Authenticate::Controller
  before_action :require_authentication

  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception
end
```
