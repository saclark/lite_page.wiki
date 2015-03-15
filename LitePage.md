In addition to extending the including class with the `LitePage::ElementFactory` module, which you can read about in [the wiki](https://github.com/saclark/lite_page/wiki/ElementFactory), the `LitePage` module defines a constructor on the including class which takes a browser instance and stores it in an instance variable named `@browser`.

It also defines a class method named `page_url` which accepts a string representing the url for the page. When the `page_url` class method is called, it defines a new `page_url` instance method that will return the url. The `page_url` instance method optionally accepts a hash of query parameters which will be appended to the returned url. Examples:

```ruby
class LoginPage
  include LitePage
  page_url('http://www.example.com/login')
end

# get the url
LoginPage.new(@browser).page_url # => 'http://www.example.com/login'

# get the url with given query parameters appended
LoginPage.new(@browser, :newuser => true).page_url # => 'http://www.example.com/login?newuser=true'
```