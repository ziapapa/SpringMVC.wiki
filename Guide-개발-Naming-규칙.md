### Table of Contents 
* [Java](#java)
  1. [Package](#java-package)
  1. [Class](#java-class)
  1. [Method](#java-method)
* [JSP](#jsp)
* [변수 (공통)](#variable)

<a name="java"/>
## Java 
  > Service의 Class 와 Method의 Naming은 **Transaction 및 기타 선언시에 영향**을 주기 때문에 **Naming Rule을 엄수**해야 합니다.


<a name="java-package"/>
### Package

   소문자로만 이루어진 최소 단위의 명사형 단어 (부득이 단어 조합이 될 경우에도 소문자만을 이용하여 단어 조합)
```
   Ex) member / casestudy / boardtype
```

<a name="java-class"/>
### Class
대문자로 시작하는 CamelCase Style의 명사형 단어에 접미어 조합.
```
    Ex) MemeberController / CaseStudyService / BoardTypeDao / QnaServiceImpl
```


<a name="jsp" />
## JSP
* File 과 Folder 모두 동일하게 소문자 Under score(_) 구분의 명사 조합.
* Folder 는 단위 프로그램 기준으로 최소단위의 단어 사용.
* File은 File 명 만으로도 해당 프로그램을 알 수 있게 `프로그램명_액션명.jsp` 조합으로 작성.
 
```
/member/member_list.jsp   
/member/member_form.jsp 
/case_study/case_study_list.jsp
/case_study/case_study_result.jsp
```