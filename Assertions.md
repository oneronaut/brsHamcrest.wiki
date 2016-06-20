You can use the brsHamcrest assertion functions in order to execute a Matcher. This will return a Boolean result from the Matcher.

If you wish to implement your own assertion function, just use the Boolean given by calling `.doMatch(<value>)` on the Matcher object. For example, `aString().doMatch("foo")` will return `True`.

---

### [brsHamcrest_Assert.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Assert.brs)

#### that(target as Dynamic, matcher as Object)
Shortcut to assertThat, designed for readability when using existing assertion functions (such as with brstest)

    assertTrue(that(foo, is(aString())))

#### assertThat(target as Dynamic, matcher as Object)
Asserts that the given Matcher returns positive against the given value

    assertThat(target as Dynamic, matcher as Object)

