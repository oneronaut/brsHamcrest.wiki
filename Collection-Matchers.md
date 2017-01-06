### [brsHamcrest_CollectionMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_CollectionMatchers.brs)

#### anEmptyCollection ()
Matcher to test the given collection contains zero elements

    assertThat([], is(anEmptyCollection()))              '= True
    assertThat({foo: "bar"}, is(anEmptyCollection()))    '= False

#### containsKeys (keyArray as Object)
Matcher to test the given collection contains the given keys

    assertThat({foo: "foo", bar: "bar"}, containsKeys(["foo", "bar"]))    '= True
    assertThat({foo: "foo"}, containsKeys(["foo", "bar"]))                '= False

#### containsKeyValuePairs (keyValuePairs as Object)
Matcher to test the given collection contains the all of the key-value pairs in the given roAssociativeArray

    assertThat({foo: "foo", bar: "bar"}, containsKeyValuePairs({foo: "foo", bar: "bar"}))    '= True
    assertThat({foo: "foo"}, containsKeyValuePairs({foo: "foo", bar: "bar"}))                '= False

#### inCollection (collection as Object)
Matcher to test a value is in a given collection

    assertThat("foo", is(inCollection(["foo", "bar"])))       '= True
    assertThat("foobar", is(inCollection(["foo", "bar"])))    '= False
