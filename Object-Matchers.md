### [develop // brsHamcrest_ObjectMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/develop/source/brsHamcrest_Matchers/brsHamcrest_ObjectMatchers.brs)
###### Available from `v1.0` ([planned release - see milestone](https://github.com/imbenjamin/brsHamcrest/milestone/1))

#### SameObjectAs (value as Object)
Matcher to test that two references are using the same object instance

    foo = {abc: 123}
    bar = foo
    assertThat(foo, is(SameObjectAs(bar)))           '= True
    assertThat(foo, is(SameObjectAs({abc: 123})))    '= False

#### IdenticalTo (value as Object)
Matcher to test that two object references are identically formed, even if they are not the same instance

    foo = {abc: 123}
    bar = {abc: 123}
    assertThat(foo, is(IdenticalTo(bar)))           '= True
    assertThat(foo, is(IdenticalTo({xyz: 789})))    '= False

