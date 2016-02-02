# Testing

webKnossos support both unit tests and integration/end-to-end (E2E) tests.

## Requirements
- Google Chrome with webdriver support
- node v0.12+

## Running Tests
```
./start
npm run webdriver
npm test
```

## Jasmine

All tests are run as [Jasmine](http://jasmine.github.io/2.3/introduction.html) tests. Jasmine can be used to write plain old unit tests or rely on Protractor to access DOM elements for E2E tests.

```
describe("A suite", function() {
  it("contains spec with an expectation", function() {
    expect(true).toBe(true);
  });
});
```

## Unit Tests

All unit tests live in the `app/assets/javascripts/test` directory and end with `.spec.coffee`. They are run by `jasmine-node` inside the node environment, but could just as well be run by protractor.

Here's is a commented unit test skeleton:

```coffee
# mock-require is used to mock require modules
mockRequire = require("mock-require")
# sinon is used for function mocks
sinon = require("sinon")
# run-async is a helper to run code (e.g. assertions) asynchronously
runAsync = require("../../helpers/run-async")

mockRequire("../../../some/unit/dependency", {
  # Construct mock to be passed to the unit under test...
})

Unit = require("../../../unit/under/test")

describe "Unit", ->

  it "should call x.foo() asynchronously", (done) ->

    x = {foo : sinon.stub()}
    Unit.bar(x)

    runAsync([
      ->
        expect(x.foo.called).toBe(true)
        done()
    ])
```
## End-to-End (E2E) tests

All E2E tests live in the `app/assets/javascripts/test` directory and end with `.2e2.coffee`.

### Protractor

[Link to API](https://angular.github.io/protractor/#/api). 

Protractor is a wedriver/selenium abstraction that allows for easy access to DOM elements. See `Helpers` section below for advice.

```
explorativeTab = element(By.css("#tab-explorative"))
```

### Helpers

[PageObject Pattern](http://martinfowler.com/bliki/PageObject.html)

All major wK pages (e.g. Dashboard, Users List, etc) should be wrapped in Page Class that has convenience methods for navigating to the page and access certain buttons / DOM elements.

```
class Dashboard extends BaseTestPage

  get : ->
    browser.get '/dashboard'

  clickButton : ->
     return @waitForButton()
      .then (btn) -> btn.click()
```

All protractor calls to elements should make sure that the element is already rendered / available in the DOM by waiting for it. Selecting an element through a CSS selection is easily done through the helper method `XYZ()`.

```
element = XYZ("#tab-explorative")
```
