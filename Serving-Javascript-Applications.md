The Ember CLI Deploy approach to Single Page Application deployment usually
involves uploading compiled assets to a data store like S3, and then serving
an `index.html` file that references those assets from your API in some way.

APPI supports this idea through Redis:

```rb
module YourAPI
  class ApplicationController < ActionController::Base
    include APPI::ServesAppsFromRedis
  end
end
```

Then in your `routes.rb` file:

```rb
Rails.application.routes.draw do
  get '/(*path)', to: "application#serve_index", defaults: { app_name: "frontend" }
end
```

Now when a user requests `http://yourappserver.com/about-us`, APPI will look for a Redis
key called `frontend:current`, and serve its content as HTML Safe text.  It's up to you to figure out how to get it there!

If you're serving the app somewhere other than root, you'll want to force a trailing
forward slash too:

```rb
Rails.application.routes.draw do
  get 'admin/(*path)', to: "application#serve_index", defaults: { 
    app_name: "admin",
    trailing_slash_at_root: true
  }
end
```

If you're serving multiple apps, be sure to get the order right!

```rb
Rails.application.routes.draw do
  get 'admin/(*path)', to: "application#serve_index", defaults: { 
    app_name: "admin",
    trailing_slash_at_root: true
  }
  
  get '/(*path)', to: "application#serve_index", defaults: { app_name: "frontend" }
end
```
