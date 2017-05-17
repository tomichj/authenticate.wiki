To add additional attributes to your user model while using Authenticate's user controller:

- extend Authenticate::UsersController
- override #user_params, permitting the new attributes(s)
- optionally, update your users#new view


### Extend Authenticate's Users Controller

Extend Authenticate's users controller, and add your additional parameters to the user_params method.

```ruby
# app/controllers/users_controller.rb
class UsersController < Authenticate::UsersController

  private

  def user_params
    params[:user].permit(:email, :password, :custom_attributes)
  end

end
```


### Routes

To use your new controller, you'll need to add the route to your new create view.

```ruby
# config/routes.rb
resources :users, controller: :users, only: :create
```


### View

Add your updated view to `app/views/users/new.html.erb`.
