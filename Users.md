APPI supports token (JWT) based User Authentication.  Now in your Users Controller:

```rb
module YourAPI
  class UsersController < BaseController
    include APPI::UserTokenController 
  end
end
```

And in your `routes.rb`:

```
Rails.application.routes.draw do

  resources :users do
    post 'token', on: :collection
  end

end
```

Now a user can request a token by issuing a `POST` request to the `users/token` endpoint, with an 
`email` and `password`.  To load that User on subsequent requests, you'll first need to add the `CurrentUser` concern.

```rb
module YourAPI
  class ApplicationController < ActionController::Base
    include APPI::RendersExceptions
    include APPI::CurrentUser
  end
end
```

Now, the `@current_user` variable with be loaded whenever the request headers include a valid token (that you just requested, right?) in the following format:

```
Authorization: bearer 1234usertokenhere56789
```

You can also encode and decode things at will with the `APPI::TokenUtil` singleton class.  Check it out.
