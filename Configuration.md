## How to configure Authenticate

Authenticate's configuration is declared in an initializer in your app in `config/initializers/authenticate.rb`. This initializer was installed when you used Authenticate's `rails generate authenticate:install` to install Authenticate.

The generated initializer will be installed with nearly all configuration options commented out. It will look something like this:

```ruby
# config/initializers/authenticate.rb
Authenticate.configure do |config|
  config.rotate_csrf_on_sign_in = true

  # config.user_model = 'User'
  # config.cookie_name = 'authenticate_session_token'
  # config.cookie_expiration = { 1.month.from_now.utc }
  # config.cookie_domain = nil
  # config.cookie_path = '/'
  # config.secure_cookie = false   # set to true in production https environments
  # config.cookie_http_only = false # set to true if you can
  # config.mailer_sender = 'reply@example.com'
  # config.crypto_provider = Authenticate::Model::BCrypt
  # config.timeout_in = 45.minutes
  # config.max_session_lifetime = 8.hours
  # config.max_consecutive_bad_logins_allowed = 4
  # config.bad_login_lockout_period = 10.minutes
  # config.password_length = 8..128
  # config.authentication_strategy = :email
  # config.redirect_url = '/'
  # config.allow_sign_up = true
  # config.routes = true
  # config.reset_password_within = 2.days
  # config.modules = []
end
```

Every Authenticate configuration option is [documented extensively](https://github.com/tomichj/authenticate/blob/master/lib/authenticate/configuration.rb).

### Required - mail sender

Set the mail sender, at least in your production environment. The default setting is:

 `config.mailer_sender = 'reply@example.com'`

Uncomment and set this to your app's mailer sender.
