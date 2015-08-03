# Philosophy

APPI is a minimal toolkit for building modern, stateless APIs, perfect for single page applications. Built with Ember CLI in mind, but framework agnostic. Designed to do small things well.  Use as much or as little as you need.

*Built by [Hugh Francis](https://github.com/hhff), MIT License, obvi*


##### APPI does these things well:
- JSONAPI Request Parsing
- JSON Web Token Authentication
- Application Wide Exception Handling
- Javascript Application Serving via Redis


##### APPI is getting better at these things:
- Slugs (Limited support for Friendly ID)
- Tokenable Resources (currently limited to `User`)
- Variable User Class
- Pagination (Via Kaminari)


##### APPI does not do these things:
- Make decisions about how you render JSON (I like [Active Model Serializers](https://github.com/rails-api/active_model_serializers))
- Take over your app like a big mud monster
- Force you into doing anything, really

# Contents:
- [Installation](https://github.com/sanctuarycomputer/appi/wiki/Installation)
- [Exception Handling](https://github.com/sanctuarycomputer/appi/wiki/Exception-Handling)
- [Resource Controllers (and JSON API Requests)](https://github.com/sanctuarycomputer/appi/wiki/Resource-Controllers)
- [User Authentication and `@current_user`](https://github.com/sanctuarycomputer/appi/wiki/Users)
- [Javascript Application Serving via Redis](https://github.com/sanctuarycomputer/appi/wiki/Serving-Javascript-Applications)
