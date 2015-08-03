APPI comes with a couple nice tools for DRY'ing up your Resource Controllers.

#### JSON API Requests

If you need to handle requests formatted for the [JSON API Spec](http://jsonapi.org/), the Rails Strong Params method isn't really going to cut the butter for you.  Instead, use APPI!

```rb
module YourAPI
  class PostsController < ApplicationController
    APPI::HandlesResources  
    
    protected

    def permitted_attributes
      [:name, :blurb]
    end

    def permitted_relationships
      [:comments]
    end
  end
end
```

#### Resource Filtering

It's a common pattern to filter a resource on its `index` action.  APPI has drop-in support for
this too:

```rb
module YourAPI
  class PostsController < ApplicationController
    APPI::HandlesResources  
    APPI::FiltersResources
    
    protected

    def permitted_attributes
      [:name, :blurb]
    end

    def permitted_relationships
      [:comments]
    end

    def permitted_filter_params
      [:status]
    end

  end
end
```

Now when you issue a `GET` request to the `posts` endpoint, you can also append `?status=publised`
to return a collection of published posts.
