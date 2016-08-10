# Testing

We are using [RSpec] for testing along with with [Capybara] for acceptance tests and [FactoryGirl] for factories. All tests can be found in the `/spec` folder and are arranged by spec type.

You can run the tests with

```bash
rspec
```

and lint/check for style violations with

```bash
rubocop
```

Or, you can run both with default rake task:

```bash
rake
```

[RSpec]: https://github.com/rspec/rspec-rails
[Capybara]: https://github.com/jnicklas/capybara
[FactoryGirl]: http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md