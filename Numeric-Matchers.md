### [brsHamcrest_NumericMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_NumericMatchers.brs)

#### closeTo (value as Float, delta as Float)
Matcher to test the given number is close to a value, within the given delta

    assertThat(foo, is(closeTo(bar, delta)))

#### greaterThan (value as Float)
Matcher to test the given number is greater than a value

    assertThat(foo, is(greaterThan(bar)))

#### greaterThanOrEqualTo (value as Float)
Matcher to test the given number is greater than or equal to a value

    assertThat(foo, is(greaterThanOrEqualTo(bar)))

#### lessThan (value as Float)
Matcher to test the given number is less than to a value

    assertThat(foo, is(lessThan(bar)))

#### lessThanOrEqualTo (value as Float)
Matcher to test the given number is less than or equal to a value

    assertThat(foo, is(lessThanOrEqualTo(bar)))

