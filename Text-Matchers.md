### [brsHamcrest_TextMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_TextMatchers.brs)

#### containsString (value as String)
Matcher to test a value contains a given String

    assertThat("foobar", containsString("foo"))    '= True
    assertThat("foobar", containsString("abc"))    '= False

#### containsStrings (arrayOfStrings as Object)
Matcher to test a value contains all strings in a given array

    assertThat("foobar", containsStrings(["foo", "bar"]))    '= True
    assertThat("foobar", containsStrings(["foo", "abc"]))    '= False

#### containsStringsInOrder (arrayOfStrings as Object)
Matcher to test a value contains all strings in a given array in the order given in the array

    assertThat("foobar", containsStringsInOrder(["foo", "bar"]))    '= True
    assertThat("foobar", containsStringsInOrder(["bar", "foo"]))    '= False

#### startsWithString (value as String)
Matcher to test a value starts with the given string

    assertThat("foobar", startsWithString("foo"))    '= True
    assertThat("foobar", startsWithString("bar"))    '= False

#### endsWithString (value as String)
Matcher to test a value ends with the given string

    assertThat("foobar", endsWithString("bar"))    '= True
    assertThat("foobar", endsWithString("foo"))    '= False

#### anEmptyString ()
Matcher to test a value is empty (whitespace counts as empty)

    assertThat("", is(anEmptyString()))       '= True
    assertThat("   ", is(anEmptyString()))    '= True
    assertThat("foobar", is(anEmptyString())) '= False

