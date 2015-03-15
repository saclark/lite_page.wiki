The LitePage source is extremely small (currently fewer than 60 lines of code, excluding yard doc comments). As such, the best way to get familiar with the library is to simply [read the source](https://github.com/saclark/lite_page/tree/master/lib) or the [yard docs](http://www.rubydoc.info/github/saclark/lite_page/LitePage).

But maybe the best way to gain an intuition for how LitePage works is by taking a look at a page class that uses LitePage, and then what that same class would look like with explicit definitions for each of the methods that would be dynamically defined using LitePage.

Thus, this....
```ruby
class LoginPage
  include LitePage
  page_url('http://www.example.com/login')

  text_field(:username, :label => 'Username')
  text_field(:password, :label => 'Password')
  button(:log_in_button, :text => 'Log In')

  def log_in(username, password)
    self.username.set(username)
    self.password.set(password)
    self.log_in_button.click
  end
end
```

Essentially expands out to this...
```ruby
class LoginPage
  def initialize(browser)
    @browser = browser
  end

  def self.page_url(query_params = {})
    uri = URI('http://www.example.com/login')
    existing_params = URI.decode_www_form(uri.query || '')
    new_params = query_params.to_a

    unless existing_params.empty? && new_params.empty?
      combined_params = existing_params.push(*new_params)
      uri.query = URI.encode_www_form(combined_params)
    end

    uri.to_s
  end

  def username
    @browser.text_field(:label => 'Username')
  end

  def password
    @browser.text_field(:label => 'Password')
  end

  def log_in_button
    @browser.button(:text => 'Log In')
  end

  def log_in(username, password)
    self.username.set(username)
    self.password.set(password)
    self.log_in_button.click
  end
end
```

## Assumptions made by LitePage
LitePage makes three basic assumptions:

- You are using `Watir Webdriver`
- You are storing the browser instance in a variable named `@browser` (provided for classes that include `LitePage`)
- All "page object" classes have an `initialize` method which expects a browser instance as its first argument (provided for classes that include `LitePage`).