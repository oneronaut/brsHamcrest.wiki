### [brsHamcrest_TextMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_TextMatchers.brs)

#### containsString (value as String)
Matcher to test a value contains a given String

    assertThat(foo, containsString(bar))

#### containsStrings (arrayOfStrings as Object)
Matcher to test a value contains all strings in a given array

    assertThat(foo, containsStrings(["string1", "string2", ...]))

#### containsStringsInOrder (arrayOfStrings as Object)
Matcher to test a value contains all strings in a given array in the order given in the array

    assertThat(foo, containsStringsInOrder(["string1", "string2", ...]))

#### startsWithString (value as String)
Matcher to test a value starts with the given string

    assertThat(foo, startsWithString("bar"))

#### endsWithString (value as String)
Matcher to test a value ends with the given string

    assertThat(foo, endsWithString("bar"))

#### anEmptyString ()
Matcher to test a value is empty (whitespace counts as empty)

    assertThat(foo, is(anEmptyString()))

