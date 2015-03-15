## Dependencies
First off, it is important to note that two basic assumptions are made by the `LitePage::ElementFactory` module:

1. You are using Watir Webdriver and it has been loaded into the application.
2. The including class has a browser instance stored in an instance variable named `@browser`

## Behind the Magic
When the `LitePage::ElementFactory` module is included or extended into a class, the following happens:

For each of the instance methods defined in the `Watir::Container` module ([view the list of methods](http://www.rubydoc.info/gems/watir-webdriver/Watir/Container)), a class method of the same name will be defined on the including class.

Each of these newly defined class methods serve to help define instance methods for locating elements that appear on the html page. This is done by choosing the appropriate class method, corresponding to the type of element you wish to describe, and passing it:

1. A name (given as a symbol) with which you wish to access the element
2. Selectors for locating the element

For example, if I wish to define an instance method for accessing a username field on a page, I would do so with the following:
```ruby
text_field(:username, :label => 'Username')
```

In essence, this will define the following instance method on the including class:
```ruby
def username
  @browser.text_field(:label => 'Username')
end
```