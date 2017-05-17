To add additional attributes to your user model while using Authenticate's user controller:

- extend Authenticate::UsersController
- override #user_params, permitting the new attributes(s)

```ruby
# app/controllers/users_controller.rb
class UsersController < Authenticate::UsersController

private

def user_params
  params[:user].permit(:email, :password, :custom_attributes)
end

end
```

Then update your routes to use your new controller:

```ruby
# config/routes.rb
resources :users, controller: :users, only: :create
```
