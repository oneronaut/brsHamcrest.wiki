### [brsHamcrest_CollectionMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_CollectionMatchers.brs)

#### anEmptyCollection ()
Matcher to test the given collection contains zero elements

    assertThat(foo, is(anEmptyCollection()))

#### containsKeys (keyArray as Object)
Matcher to test the given collection contains the given keys

    assertThat(foo, containsKeys([key1, key2, ...]))

#### containsKeyValuePairs (keyValuePairs as Object)
Matcher to test the given collection contains the all of the key-value pairs in the given roAssociativeArray

    assertThat(foo, containsKeyValuePairs({key1: value1, key2: value2, ...}))

#### inCollection (collection as Object)
Matcher to test a value is in a given collection

    assertThat(foo, is(inCollection(bar)))
