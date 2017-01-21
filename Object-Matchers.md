### [develop // brsHamcrest_ObjectMatchers.brs] (https://github.com/imbenjamin/brsHamcrest/blob/develop/source/brsHamcrest_Matchers/brsHamcrest_ObjectMatchers.brs)
###### Available from `v1.0` ([planned release - see milestone](https://github.com/imbenjamin/brsHamcrest/milestone/1))

#### sameObjectAs (value as Object)
Matcher to test that two references are using the same object instance

    foo = {abc: 123}
    bar = foo
    assertThat(foo, is(sameObjectAs(bar)))           '= True
    assertThat(foo, is(sameObjectAs({abc: 123})))    '= False

