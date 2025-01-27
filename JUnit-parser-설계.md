# Overview
JUnit test framework에 대한 테스트 결과 파일 파싱을 위한 설계를 진행

# 검토
사전에 알아본 내용
- JUnit 테스트 결과는 XML 파일로 출력이 가능하다.
  - [JUnit result XML file format](https://github.com/testmoapp/junitxml?tab=readme-ov-file)
- 각 테스트 클래스마다 1개의 파일로 생성된다.
- 물론 gradle 코드를 수정하여 1개의 파일로 merge된 상태로 만들 수 있긴 하다.

# 설계
## 1안) 유저가 직접 1개의 파일로 merge하고 사용하도록 하는 방안
- 장점 : 구현이 간단해짐
- 단점 : 유저가 gradle에 추가적인 코드를 작성해줘야 함

## 2안) 유저가 파일 경로만 명시해주면, reporter에서 알아서 XML파일을 찾아서 결과를 리포팅 하는 방안
- 장점 : 유저의 사용법이 간단해짐 (단순 테스트 결과 파일 경로만 명시하면 됨)
- 단점 : 직접 구현해야하는 부분이 더 많아짐. XML파일로 출력을 위한 gradle 코드 수정은 여전히 필요한 상황(근데 이거는 필수임)

결론 : 유저 편의성 + 일관된 결과 format을 사용하기 위해, 2안으로 진행.

# 구현
--> 2안으로 진행. 단, 유저는 1개의 디렉토리 하위에 모든 테스트 결과 파일을 위치시켜야 함.

## 1. JUnit XML result format
```kotlin
package me.practice.springjunit

import org.junit.jupiter.api.DisplayName
import org.junit.jupiter.api.Nested
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import kotlin.test.assertEquals

/**
 * ref : https://kotlinlang.org/docs/jvm-test-using-junit.html#run-a-test
 * Junit 테스트 결과 파일이 어떤 형식으로 나오는지 확인하기 위한 간단 테스트 코드
 */
class JunitBasicTest {
    @DisplayName("1과 2를 더하면, 3이 된다.")
    @Test
    fun plusTest() {
        val a = 1
        val b = 2
        assertEquals(3, a + b)
    }

    @DisplayName("1에서 2를 빼면, -1이 된다.")
    @Test
    fun minusTest() {
        val a = 3
        val b = 2
        assertEquals(-1, a - b) // 일부러 틀리게 함
    }
}
```

filename : `TEST-me.practice.springjunit.JunitBasicTest.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="me.practice.springjunit.JunitBasicTest" tests="2" skipped="0" failures="1" errors="0" timestamp="2024-12-22T13:58:54" hostname="gimjaejuns-MacBook-Air.local" time="0.013">
  <properties/>
  <testcase name="1과 2를 더하면, 3이 된다." classname="me.practice.springjunit.JunitBasicTest" time="0.01"/>
  <testcase name="1에서 2를 빼면, -1이 된다." classname="me.practice.springjunit.JunitBasicTest" time="0.003">
    <failure message="org.opentest4j.AssertionFailedError: expected: &lt;-1&gt; but was: &lt;1&gt;" type="org.opentest4j.AssertionFailedError">org.opentest4j.AssertionFailedError: expected: &lt;-1&gt; but was: &lt;1&gt;
	at app//org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at app//org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at app//org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at app//org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at app//org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1156)
	at app//kotlin.test.junit5.JUnit5Asserter.assertEquals(JUnitSupport.kt:32)
	at app//kotlin.test.AssertionsKt__AssertionsKt.assertEquals(Assertions.kt:63)
	at app//kotlin.test.AssertionsKt.assertEquals(Unknown Source)
	at app//kotlin.test.AssertionsKt__AssertionsKt.assertEquals$default(Assertions.kt:62)
	at app//kotlin.test.AssertionsKt.assertEquals$default(Unknown Source)
	at app//me.practice.springjunit.JunitBasicTest.minusTest(JunitBasicTest.kt:27)
	at java.base@17.0.9/java.lang.reflect.Method.invoke(Method.java:568)
	at java.base@17.0.9/java.util.ArrayList.forEach(ArrayList.java:1511)
	at java.base@17.0.9/java.util.ArrayList.forEach(ArrayList.java:1511)
</failure>
  </testcase>
  <system-out><![CDATA[]]></system-out>
  <system-err><![CDATA[]]></system-err>
</testsuite>
```

## 2. JS file read
```javascript
const fs = require('fs');
const files = fs.readdirSync(DIR_PATH); // return list of file and directories
console.log(files)
/*
[
  'TEST-me.practice.springjunit.JunitBasicTest$Describe_divide$Context_when_divide_by_zero.xml',
  'TEST-me.practice.springjunit.JunitBasicTest.xml',
  'TEST-me.practice.springjunit.SpringJunitApplicationTests.xml',
  'test-dir'
]
*/
```
참고로 JUnit test 결과는 기본적으로 하위 dir 없이 모두 파일로 출력됨 

