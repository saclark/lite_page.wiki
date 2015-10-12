The `LitePage::PageInitializers` module provides two helper methods for instantiating page objects and driving the browser to their urls.

If you are using Cucumber, this module is intended to be included in the `World` instance like so:
```ruby
World(LitePage::PageInitializers)
```

## Expected Interface
It is important to note that the methods provided by this module (which accept a class name) expect that the given class's constructor takes a browser instance as its first and only argument. In addition, the `visit` method provided by this module also expects that the given class has a `page_url` instance method defined which returns the page's url, which you will learn more about below.

## `on`
The `on` method takes a page class and returns an instance of it. By default, `@browser` will be passed to the class's constructor when instantiating but you may pass a different browser instance as the second parameter if desired. You may also pass a block, in which case the class instance will be passed to it.

__Examples__:
```ruby
on(LoginPage).login

# using a different browser
on(LoginPage, @my_other_browser).login

# passing a block
on(LoginPage) do |page|
  page.login
end

# passing a block and using a different browser
on(LoginPage, @my_other_browser) do |page|
  page.login
end
```

## `visit`
The `visit` method takes a page class, drives the browser to that page's url, and returns an instance of the class. Optionally, you may pass in, as a second argument, a hash of query parameters to append to the page url that gets visited. As such, the `visit` method expects the given page class to have a `page_url` instance method defined which returns the page url. If the `page_url` instance method accepts any arguments, the query parameters hash will be passed to it, otherwise, they will be ignored. Classes that include `LitePage` and have defined a page url (via the `page_url` class method, e.g. `page_url('http://www.example.com/login')`) are eligible to be passed to the `visit` method.

Just like the `on` method, `@browser` will be passed to the class's constructor by default when instantiating the class but you may pass a different browser instance as the third parameter to `visit`, if desired. Similarly, you may also pass a block, in which case the class instance will be passed to it.

__Examples__:
```ruby
visit(LoginPage).login

# with query parameters
visit(LoginPage, :newuser => true).login

# using a different browser (no query parameters)
visit(LoginPage, {}, @my_other_browser).login

# using a different browser (with query parameters)
visit(LoginPage, { :newuser => true }, @my_other_browser).login

# passing a block
visit(LoginPage) do |page|
  page.login
end

# using all the things
visit(LoginPage, { :newuser => true }, @my_other_browser) do |page|
  page.login
end
```