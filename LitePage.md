The `LitePage` module defines a constructor on the including class which takes a browser instance and stores it in an instance variable named `@browser`. It also defines two class methods:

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

## `def_elements`
This method is used to define instance methods on the class for getting elements. It accepts the _name_ of the instance variable containing the browser instance (not an actual reference, e.g. `:@browser` _not_ `@browser`) and a hash of key-value pairs used to define methods for accessing certain elements where the key is the name of the method to be defined and the value is an array whose first element is the name of the method to be called on the browser instance and whose subsequent elements are the arguments to be used when calling that method. For example, the following:
```ruby
def_elements(:@browser, {
  :username_field => [:text_field, :id => 'username'],
  :password_field => [:text_field, :id => 'password'],
  :log_in_button => [:button, :value => 'Log In']
})
```

is equivalent to the following:
```ruby
def username_field(selectors = {})
  @browser.text_field({:label => 'username'}.merge(selectors))
end

def password_field(selectors = {})
  @browser.text_field({:label => 'password'}.merge(selectors))
end

def log_in_button(selectors = {})
  @browser.button({:text => 'Log In'}.merge(selectors))
end
```

Note that the defined methods accept additional selectors as an optional parameter. This is useful for situations where you may have a collection of similar elements for which you wish to access individual elements using one-off selection criteria, such as the text it contains. For example:

```ruby
# In your page object
def_elements(:@browser, :user_table_row => [:div, :class => 'table-row'])

# Later on in your code
page.user_table_row(:text => /John Smith/)
```

