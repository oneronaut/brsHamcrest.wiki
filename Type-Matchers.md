### [brsHamcrest_TypeMatchers.brs](https://github.com/imbenjamin/brsHamcrest/blob/master/source/brsHamcrest_Matchers/brsHamcrest_TypeMatchers.brs)

#### aArray ()
Matcher to test the type is an Array

    assertThat(["foo", "bar"], is(aArray()))    '= True
    assertThat("foobar", is(aArray()))          '= False

#### anArray ()
A grammatically correct shortcut to the Array type Matcher

    assertThat(["foo", "bar"], is(anArray()))    '= True
    assertThat("foobar", is(anArray()))          '= False

#### aAssociativeArray ()
Matcher to test the type is an Associative Array

    assertThat({foo: "bar"}, is(aAssociativeArray()))    '= True
    assertThat("foobar", is(aAssociativeArray()))        '= False

#### anAssociativeArray ()
A grammatically correct shortcut to the Associative Array type Matcher

    assertThat({foo: "bar"}, is(anAssociativeArray()))    '= True
    assertThat("foobar", is(anAssociativeArray()))        '= False

#### aBoolean ()
Matcher to test the type is a Boolean

    assertThat(True, is(aBoolean()))       '= True
    assertThat("foobar", is(aBoolean()))   '= False

#### aDouble ()
Matcher to test the type is a Double

    assertThat(2.3#, is(aDouble()))        '= True
    assertThat("foobar", is(aDouble()))    '= False

#### aFloat ()
Matcher to test the type is a Float

    assertThat(2.01, is(aFloat()))        '= True
    assertThat("foobar", is(aFloat()))    '= False

#### aFunction ()
Matcher to test the type is a Function

    foo = function()
    end function
    assertThat(foo, is(aFunction()))         '= True
    assertThat("foobar", is(aFunction()))    '= False

#### aInteger ()
Matcher to test the type is an Integer

    assertThat(5, is(aInteger()))           '= True
    assertThat("foobar", is(aInteger()))    '= False

#### anInteger ()
A grammatically correct shortcut to the Integer type Matcher

    assertThat(5, is(anInteger()))           '= True
    assertThat("foobar", is(anInteger()))    '= False

#### aInvalid ()
Matcher to test the type is an Invalid

    assertThat(Invalid, is(aInvalid()))     '= True
    assertThat("foobar", is(aInvalid()))    '= False

#### anInvalid ()
A grammatically correct shortcut to the Invalid type Matcher

    assertThat(Invalid, is(anInvalid()))     '= True
    assertThat("foobar", is(anInvalid()))    '= False

#### aLongInteger ()
Matcher to test the type is a LongInteger

    assertThat(9876543210&, is(aLongInteger()))    '= True
    assertThat("foobar", is(aLongInteger()))       '= False

#### aNumber ()
Matcher to test the type is one of the numeric types (Float/Double/Integer/LongInteger)

    assertThat(5, is(aNumber()))              '= True
    assertThat(2.01, is(aNumber()))           '= True
    assertThat(2.3#, is(aNumber()))           '= True
    assertThat(9876543210&, is(aNumber()))    '= True
    assertThat("foobar", is(aNumber()))       '= False

#### aString ()
Matcher to test the type is a String

    assertThat("foobar", is(aString()))    '= True
    assertThat(5, is(aString()))           '= False

