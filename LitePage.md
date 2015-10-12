The `LitePage` module defines a constructor on the including class which takes a browser instance and stores it in an instance variable named `@browser`. It also defines a `page_url` class method.

## `page_url`
This method accepts a string representing the url for the page. When the `page_url` class method is called, it defines a new `page_url` instance method that will return the url. The `page_url` instance method optionally accepts a hash of query parameters which will be appended to the returned url.

__Examples__:
```ruby
class LoginPage
  include LitePage
  page_url('http://www.example.com/login')
end

browser = Watir::Browser.new
page = LoginPage.new(browser)

page.page_url
# => 'http://www.example.com/login'

page.page_url(:newuser => true)
# => 'http://www.example.com/login?newuser=true'
```

