### [brsHamcrest_CoreMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_CoreMatchers.brs)

#### is (Matcher as Object)
Decorates another Matcher, retaining its behaviour, but allowing tests to be slightly more expressive.

    assertThat("foobar", is(aString()))    '= True
    assertThat(5, is(aString()))           '= False

#### isNot (matcher as Object) as Object
Creates a matcher that wraps an existing matcher, but inverts the logic by which it will match.

    assertThat(5, isNot(aString()))           '= True
    assertThat("foobar", isNot(aString()))    '= False

#### allOf (arrayOfMatchers as Object)
Creates a matcher that checks against array of matchers, only passing if all matchers are positive. The equivalent of joining Matchers with AND operators.

    assertThat("foo", is(allOf([aString(), inCollection(["foo", "bar"])])))    '= True
    assertThat("foo", is(allOf([aNumber(), inCollection(["foo", "bar"])])))    '= False

#### anyOf (arrayOfMatchers as Object)
Creates a matcher that checks against array of matchers, passing if any of the matchers are positive. The equivalent of joining Matchers with OR operators.

    assertThat("foo", is(anyOf([aNumber(), inCollection(["foo", "bar"])])))    '= True
    assertThat("foo", is(anyOf([aNumber(), inCollection(["bar", "abc"])])))    '= False

#### noneOf(arrayOfMatchers as Object)
Creates a matcher that checks against array of matchers, only passing if none of the matchers are positive. The equivalent of joining Matchers with AND NOT operators.

    assertThat("foo", is(noneOf([aNumber(), inCollection(["bar", "abc"])])))    '= True
    assertThat("foo", is(noneOf([aString(), inCollection(["bar", "abc"])])))    '= False
