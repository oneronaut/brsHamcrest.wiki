### [brsHamcrest_CoreMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_CoreMatchers.brs)

#### is (Matcher as Object)
Decorates another Matcher, retaining its behaviour, but allowing tests to be slightly more expressive.

    assertThat(foo, is(aString()))

#### isNot (matcher as Object) as Object
Creates a matcher that wraps an existing matcher, but inverts the logic by which it will match.

    assertThat(foo, isNot(aString()))

#### allOf (arrayOfMatchers as Object)
Creates a matcher that checks against array of matchers, only passing if all matchers are positive.

    assertThat(foo, is(allOf([aString(), inCollection(bar)])))

#### anyOf (arrayOfMatchers as Object)
Creates a matcher that checks against array of matchers, passing if any of the matchers are positive.

    assertThat(foo, is(anyOf([aString(), inCollection(bar)])))

#### noneOf(arrayOfMatchers as Object)
Creates a matcher that checks against array of matchers, only passing if none of the matchers are positive.

    assertThat(foo, is(noneOf([aString(), inCollection(bar)])))
