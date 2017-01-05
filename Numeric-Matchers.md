### [brsHamcrest_NumericMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_NumericMatchers.brs)

#### closeTo (value as Float, delta as Float)
Matcher to test the given number is close to a value, within the given delta

    assertThat(8, is(closeTo(10, 5)))    '= True
    assertThat(8, is(closeTo(10, 1)))    '= False

#### greaterThan (value as Float)
Matcher to test the given number is greater than a value

    assertThat(10, is(greaterThan(5)))    '= True
    assertThat(10, is(greaterThan(12)))   '= False

#### greaterThanOrEqualTo (value as Float)
Matcher to test the given number is greater than or equal to a value

    assertThat(5, is(greaterThanOrEqualTo(3)))    '= True
    assertThat(5, is(greaterThanOrEqualTo(5)))    '= True
    assertThat(5, is(greaterThanOrEqualTo(8)))    '= False

#### lessThan (value as Float)
Matcher to test the given number is less than to a value

    assertThat(3, is(lessThan(5)))    '= True
    assertThat(3, is(lessThan(1)))    '= False

#### lessThanOrEqualTo (value as Float)
Matcher to test the given number is less than or equal to a value

    assertThat(5, is(lessThanOrEqualTo(7)))    '= True
    assertThat(5, is(lessThanOrEqualTo(5)))    '= True
    assertThat(5, is(lessThanOrEqualTo(3)))    '= False

