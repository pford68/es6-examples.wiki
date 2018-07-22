They function like decorators in Python.  They have essentially the same syntax as Java annotations, but their function is more about AOP.[1](#es2018)


## Syntax
They are prefixed with an `@` symbol and placed immediately before the code being decorated, again like annotations.[2](#draft)  The decorator is followed by parentheses, which is a parameter list sent to the decorator.

### Example
```javascript
@log()
@immutable()
class Example {
  @time('demo')
  doSomething() {
    //
  }
}
```

* You can use as many decorators on the same piece of code as you desire.
* Decorators will be applied in the order that you declare them.


## Notes
1.<a name="es2018"></a>This is not an es2015 feature.  It is planned for a future ECMAScript release.
1.<a name="draft"></a>Note: at the time of writing, the decorators are currently in “Stage 2 Draft” form, meaning that they are mostly finished but still subject to changes.

## References
* https://www.sitepoint.com/javascript-decorators-what-they-are/