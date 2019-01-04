AceCounter+ Script는 javascript 기반의 로그분석 서비스 입니다.  
웹페이지에 공통스크립트 노출만으로 쉽게 분석 결과를 모니터링 할 수 있습니다.
> 주의 :  
> AceCounter+ 스크립트가 설치 되어 있는 페이지만 분석/수집이 가능합니다.  
> 분석하고자 하는 사이트의 전체 페이지에 분석스크립트가 삽입될 수 있도록 설정해야 합니다.

# 환경
AceCounter+ Script는 ECMAScript5 환경에 최적화 되어있습니다.  
* [ECMAScript5 브라우저 별 적용사항 확인](http://kangax.github.io/compat-table/es5/)  


# 구조
AceCounter+ 는 공통스크립트를 기반으로 정보를 확인하여 AceCounter+ 송출서버에서 실제 스크립트를 내려 받아 사용합니다.  
![동작플로우](./assets/acp_flow.png)  
* 공통스크립트 크기 : 1.4 kb  
* 송출스크립트 크기 : 24 kb

```diff
- 참고사항)  
사용자가 페이지 로딩이 완료되기 전에 브라우저를 종료하거나 다른 링크(컨텐츠 클릭)로 이동할 경우
수집률이 다소 차이가 있을 수 있습니다.
```

# 목차
1. [공통스크립트 다운로드 및 설치]()
2. [공통스크립트 설치]()
3. [기능별 환경변수 설정]()
4. [상품 환경변수 설정]()
5. [기타 페이지 설정]()
6. [가상 페이지 설정]()
7. [SPA(Single Page Application) 환경 설정]()

<br></br><br></br>

# 1. 공통스크립트 다운로드 및 설치

설치 파일 다운로드 과정과 내용을 설명합니다.  

### 1단계: 분석스크립트 파일 다운로드
[AceCounter+ 관리자 페이지] 에서 분석스크립트 파일(확장자:zip) 다운로드합니다.
1. [AceCounter Plus 서비스 페이지](https://new.acecounter.com/common/front)에 접속합니다.
2. 사이트에 로그인 합니다.
3. 서비스 관리 클릭
4. 분석스크립트 클릭
5. 서비스 목록 중 Web Free, Web Trial에서 다운로드 버튼 클릭

### 2단계 : 압축해제 
다운로드 한 분석스크립트 ZIP파일을 PC 하드디스크에 저장하여 압축을 해제합니다.
[zip](https://user-images.githubusercontent.com/17775325/42153057-f198ec22-7e1c-11e8-9613-5e1ea5d4539a.PNG)

### 3단계 : 파일확인
* `/samples` : 제품상세, 구매완료, 상품검색 페이지 분석스크립트 파일이 들어 있는 폴더
* `AceCounter Plus_Script_v9.txt` : 공통스크립트 파일
* `1-Product.txt` : 제품 및 구매완료 변수 목록
* `2-Variable.txt` : 환경변수 파일 목록

### 4단계 : 공통스크립트 설치
공통스크립트 설치는 아래 가이드를 확인하세요.  
* [공통스크립트 설치](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98)

<br></br><br></br>

# 2. 공통스크립트 설치
공통스크립트 설치 방법 가이드입니다.  

> AceCounter+ 스크립트가 설치 되어 있는 페이지만 분석/수집이 가능합니다.  

# 구성
* [2.1 설치 방법](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#21-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95)
    - [a. 공통 파일로 설치하기 (권장)- javascript](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#a-%EA%B3%B5%ED%86%B5-%ED%8C%8C%EC%9D%BC%EB%A1%9C-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0-%EA%B6%8C%EC%9E%A5---javascript)
    - [b. 직접 설치하기](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#b-%EC%A7%81%EC%A0%91-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)
    - [c. 기타 - php 설정 확인](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#c-%EA%B8%B0%ED%83%80---php-%EC%84%A4%EC%A0%95-%ED%99%95%EC%9D%B8)    
* [2.2 설치 시 주의사항](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#22-%EC%84%A4%EC%B9%98-%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD---%ED%95%84%EB%8F%85)
    - [a. 공통스크립트 Service ID 및 태그 값 확인](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#a-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-service-id-%EB%B0%8F-%ED%83%9C%EA%B7%B8-%EA%B0%92-%ED%99%95%EC%9D%B8)
    - [b. Script 태그 중복 삽입 에러](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#b-script-%ED%83%9C%EA%B7%B8-%EC%A4%91%EB%B3%B5-%EC%82%BD%EC%9E%85-%EC%97%90%EB%9F%AC)

# 2.1 설치 방법
[서비스 관리 페이지](https://new.acecounter.com)에서 복사 및 다운로드(AceCounter Plus_Script_v9.txt) 한 공통스크립트를 웹페이지에 노출시킵니다.  
공통스크립트는 가급적 `footer` 영역에 노출 시키기를 권장합니다.  

> Q : 반드시 footer영역을 사용해야 하나요?  
> `footer` 영역이 없다면 `head`, `body` 영역에 삽입해도 동작에 문제는 없습니다.  
> 다만 상세분석을 위한 `환경변수 삽입시 문제를 발생`시킬 수 있기 때문에 아래 가이드를 참조 부탁드립니다.  
> * [환경변수 사용시 주의사항](./3.-%E1%84%92%E1%85%AA%E1%86%AB%E1%84%80%E1%85%A7%E1%86%BC%E1%84%87%E1%85%A7%E1%86%AB%E1%84%89%E1%85%AE-%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC.md#3-1-)

```diff
- 참고사항)  
사용자가 페이지 로딩이 완료되기 전에 브라우저를 종료하거나 다른 링크(컨텐츠 클릭)로 이동할 경우
수집률이 다소 차이가 있을 수 있습니다.
```


### a. 공통 파일로 설치하기 (권장) - Javascript
별도의 `common`파일을 생성하고 노출을 원하는 페이지에 `common`파일을 링크합니다.   

> Q : 공통파일을 사용하는 이유는 뭔가요?  
> 일반적으로 웹페이지는 다양하나 형태의 동적인 컨텐츠를 관리하기 때문에 
> AceCounter+ 공통스크립트는 별도의 js파일로 분리하여 관리하시기를 권장합니다.

![설치2](./assets/inst_01.png)
```html
<footer>
    <script type="text/javascript" src="AcpCommon.js">    
    </script>
</footer>
```
### b. 직접 설치하기
노출을 원하는 페이지에 `script`태그를 사용하여 공통스크립트를 직접 노출 시킵니다.  
> 공통 파일을 사용하지 않는 경우 모든 콘텐츠 HTML 페이지에 공통스크립트를 설치해야 합니다.

![설치1](./assets/inst_00.png)
```html
<footer>
    <script type="text/javascript">
        var _AceTM = (function (_j, _s, _b, _o, _y) {
            //중략
        })(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
    </script>
</footer>
```
### c. 기타 - php 설정 확인
FTP 접속후 도메인에 연결되는 기본 페이지 확인 :
기본페이지 `index.php`

기본페이지인 index.php 파일을 열어 include 파일이 있는지 확인 :
#### index.php
```php
</div>
<? include("AcpCommon.php"); ?>
```

AcpCommon.php 파일이 다른페이지에도 include 되고 있는지 확인 :
#### other.php
```php
</div>
<? include("AcpCommon.php"); ?>
```
<br></br>
# 2.2 설치 시 주의사항 - 필독
AceCounter+ 공통스크립트 설치시 자주 발생하는 사항입니다.  

### a. 공통스크립트 Service ID 및 태그 값 확인
일반적으로 [서비스 관리 페이지](https://new.acecounter.com)에서 제공해드리는 공통스크립트에는 고객님에 해당하는 Service ID와 태그 값이 자동으로 입력 되어있습니다.

```javascript
var _AceTM = (function (_j, _s, _b, _o, _y) {
        //중략
    })({ServiceID},{tag}, 'atm.acecounter.com','ac.js',window._AceTM||{});
```

여러개의 서비스에서 AceCounter+ 를 사용 중에 간혹 다른 서비스에 공통스크립트를 그대로(혹은 복사) 사용하시는 경우가 종종 발생합니다.  

반드시 신규 서비스 사용시 [서비스 관리 페이지](https://new.acecounter.com)를 통하여 다운로드 하시기를 권장해드립니다.  
<br></br>
### b. Script 태그 중복 삽입 에러
설치 페이지 및 설치 파일(`AceCounter Plus_Script_v9.txt`)에서 제공하는 스크립트는 `script 태그가 포함`되어 있습니다.  
아래와 같이 중복 삽입된 사례가 많으니 주의하십시요.

#### AcpCommon.js :
```html
<!--AceCounter-Plus Log Gathering for AceTag Manager V.9.2.20170103-->
<script type="text/javascript">
var _AceTM = (function (_j, _s, _b, _o, _y) {
        //중략
    })(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
</script>
<!--AceCounter-Plus Log Gathering for AceTag Manager End -->
```
#### 고객페이지.html :
```html
<footer>
    <script type="text/javascript" src="AcpCommon.js">
        //AcpCommon.js 내에 script태그가 존재하여 에러 발생!!!
    </script>
</footer
```

<br></br><br></br>

# 3. 기능별 환경변수 설정
기능별 환경변수를 설치하기 위한 가이드 입니다.

> 압축파일에 있는 `2-Variables.txt` 파일에 기능별 환경변수가 들어가 있습니다.  

# 구성
* [3.1 환경변수 사용시 주의사항 - 필독](https://github.com/nhnent/ace.guide.script/wiki/3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#31-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%82%AC%EC%9A%A9%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD---%ED%95%84%EB%8F%85)
* [3.2 회원관련 변수](https://github.com/nhnent/ace.guide.script/wiki/3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#32-%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A0%A8-%EB%B3%80%EC%88%98)
    - [a. 회원가입](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#a-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
    - [b. 회원로그인](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#b-%ED%9A%8C%EC%9B%90%EB%A1%9C%EA%B7%B8%EC%9D%B8)
    - [c. 회원탈퇴](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#c-%ED%9A%8C%EC%9B%90%ED%83%88%ED%87%B4)
* [3.3 내부검색어 변수](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#33-%EB%82%B4%EB%B6%80%EA%B2%80%EC%83%89%EC%96%B4-%EB%B3%80%EC%88%98)
* [3.4 크로스도메인 설정](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#34-%ED%81%AC%EB%A1%9C%EC%8A%A4%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EC%A0%95)

# 3.1 환경변수 사용시 주의사항 - 필독
AceCounter+ 공통스크립트는 아래와 같은 Load 과정을 갖습니다.  
![로딩](./assets/faq_00.png)  

공통스크립트 설치 위치 전에 환경변수가 정의 되어 있지 않다면 로드 과정에서 변수를 인식하지 못하게 됩니다.  

```diff
- 기능별 환경변수, 제품 환경변수는 반드시 공통스크립트 상단에 기입되도록 작성되어야 합니다.
```

![설치위치](./assets/diff.png)  

# 3.2 회원관련 변수

> Check Point!   
> 환경변수 스크립트는 반드시 공통스크립트보다 상단에 위치해야 합니다.

### a. 회원가입
* `회원가입 아이디(uJoin)`에 대해 `실제 사용중인 변수`와 연동할 수 있도록 설정합니다.
* **PHP** 사이트에서는 `'<?=$ID변수?>'`, **ASP** 사이트에서는 `'<%=ID변수'%>'`로 입력합니다.

```html
<!-- 회원가입 변수설정 시작 -->
<script language='javascript'>
    var _AceTM=(_AceTM||{});
    _AceTM.uJoin='<?=$memberId?>'; // 회원가입 고유 값
    _AceTM.uWorth=0; // 회원가입 가치(선택)
</script>
<!-- 회원가입 변수설정 끝 -->

<!-- 중간코드 생략 -->

<!-- 공통스크립트 시작 -->
<script type="text/javascript">
var _AceTM = (function (_j, _s, _b, _o, _y) {
    // 코드생략
})(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
</script>
<!-- 공통스크립트 끝 -->
```

> Check Point!  
> 공통스크립트 코드는 예시입니다.  
> 아래 링크를 참조하시어 페이지 마다 한 번만 로드 될 수 있도록 적용부탁드립니다.
> * [공통스크립트 설치 > 공통 파일로 설치하기](./2.-%EA%B3%B5%ED%86%B5%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98.md#a-javascript)

### b. 회원로그인
* `회원로그인 아이디(uID)`에 대해 실제 `사용중인 변수`와 연동할 수 있도록 설정합니다.
* **PHP**사이트에서는 `'<?=$ID변수?>'`, **ASP**사이트에서는 `'<%=ID변수%>'`로 입력합니다.

> uID(회원 아이디)는 40자 이하로 작성해주셔야 합니다.

```html
<!-- 회원로그인 변수설정 시작 -->
<script language='javascript'>
var _AceTM=(_AceTM||{});
    _AceTM.Login={
        uID:'<?=$id?>',     // 로그인사용자 고유값
        uAge:<?=$age?>,     // 로그인사용자 나이
        uGender:'<?=$gender?>', // 로그인사용자 성별(man | woman)
        uGroup1:'', // 사용자 정의변수 1 ( 1 ~ 10 정수값)
        uGroup2:'', // 사용자 정의변수 2 ( 1 ~ 10 정수값)
        uGroup3:''  // 사용자 정의변수 3 ( 1 ~ 10 정수값)
    }
</script>
<!-- 회원로그인 변수설정 끝 -->

<!-- 중간코드 생략 -->

<!-- 공통스크립트 시작 -->
<script type="text/javascript">
var _AceTM = (function (_j, _s, _b, _o, _y) {
    // 코드생략
})(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
</script>
<!-- 공통스크립트 끝 -->
```


### c. 회원탈퇴
* `회원탈퇴 아이디(uWithdraw)`에 대해 실제 `사용중인 변수`와 연동할 수 있도록 설정합니다.
* **PHP**사이트에서는 `'<?=$ID변수?>'`, **ASP**사이트에서는 `'<%=ID변수%>'`로 입력합니다.

```html
<!-- 회원탈퇴 변수설정 시작 -->
<script language='javascript'>
    var _AceTM=(_AceTM||{}); _AceTM.uWithdraw='<?=$memberId?>'; // 회원탈퇴 고유값
</script>
<!-- 회원탈퇴 변수설정 끝 -->

<!-- 중간코드 생략 -->

<!-- 공통스크립트 시작 -->
<script type="text/javascript">
var _AceTM = (function (_j, _s, _b, _o, _y) {
    // 코드생략
})(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
</script>
<!-- 공통스크립트 끝 -->
```


# 3.3 내부검색어 변수
* 사이트 내부에서 검색기능을 제공하는 경우, 어떤 검색어를 많이 검색하는지 수집합니다.
* `내부검색어(pSearch)`에 대해 실제 `사용중인 변수`와 연동할 수 있도록 설정해주어야 합니다.
* **PHP**사이트에서는 `'<?=$ID변수?>'`, **ASP**사이트에서는 `'<%=ID변수%>'`로 입력합니다.
* 사이트 내부에 검색기능이 없는 경우, 해당 변수는 세팅하지 않으셔도 됩니다.

```html
<!-- 내부검색어 변수설정 시작 -->
<script language='javascript'>
    var _AceTM=(_AceTM||{}); _AceTM.pSearch='<?=$search?>'; //사이트내부검색어
</script>
<!-- 내부검색어 변수설정 끝 -->

<!-- 중간코드 생략 -->

<!-- 공통스크립트 시작 -->
<script type="text/javascript">
var _AceTM = (function (_j, _s, _b, _o, _y) {
    // 코드생략
})(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
</script>
<!-- 공통스크립트 끝 -->
```


# 3.4 크로스도메인 설정
* 관리자페이지 `서비스정보 > 정보수정` 메뉴에서도 도메인을 추가해주셔야 합니다.
* 추가 도메인을 포함한 설정 변수를 공통스크립트 상단에 추가해주시면 됩니다.
* **도메인이 여러개일 경우 `','(Comma)`로 구분하여 설정해주세요.** ex)www.a.com,www.b.com

```html
<!--
    기존 사용 도메인 : www.acecounter.com
    추가 이용 도메인 : www.nhnace.co.kr
-->
<!-- 크로스도메인 설정 시작 -->
<script type="text/javascript">
var _AceTM=(_AceTM||{});_AceTM.crossDomain='www.nhnace.co.kr'; //추가분석할 도메인
</script>
<!-- 크로스도메인 설정 끝 -->

<!-- 공통스크립트 시작 -->
<script type="text/javascript">
var _AceTM = (function (_j, _s, _b, _o, _y) {
    // 코드생략
})(0,'0', 'atm.acecounter.com','ac.js',window._AceTM||{});
</script>
<!-- 공통스크립트 끝 -->
```

<br></br><br></br>

# 4. 상품 환경변수 설정
제품 환경변수를 설치하기 위한 가이드 입니다.

> Check Point!   
> 환경변수 스크립트는 반드시 공통스크립트보다 상단에 위치해야 합니다.
> * [환경변수 사용시 주의사항](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#31-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%82%AC%EC%9A%A9%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD---%ED%95%84%EB%8F%85)  

# 구성
* [4.1 제품 설정 방법](./4.-%EC%83%81%ED%92%88-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#41-%EC%A0%9C%ED%92%88-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95)
* [4.2 제품상세 페이지 설정](./4.-%EC%83%81%ED%92%88-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#42-%EC%A0%9C%ED%92%88%EC%83%81%EC%84%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95)
* [4.3 구매완료 페이지 설정](./4.-%EC%83%81%ED%92%88-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95#43-%EA%B5%AC%EB%A7%A4%EC%99%84%EB%A3%8C-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95)

# 4.1 제품 설정 방법
압축 파일에 있는 1-Product.txt 파일에 제품관련 변수들을 확인하실 수 있습니다.  
제품상세, 구매완료 변수들은 각각 처리되는 페이지에서 변수에 맞게 값을 넣어주시면 됩니다.  
제품관련 옵션이 있을 경우 선택적으로 설정해주시면 됩니다.  

```html
<!--AceCounter Plus eCommerce Product Start -->
<script language='javascript'>
var _AceTM=(_AceTM||{});
_AceTM.Product={
        pCode:'',  //제품아이디(필수)
        pName:'',  //제품이름(필수)
        pPrice:'',  //판매가(필수)
        pCategory:'', //제품 카테고리명(선택)
    pImageURl:'',//제품이미지url 주소(필수)
        pLink:'',//제품상세페이지 주소(선택)
    oItem:[]
};
</script>
<!--AceCounter Plus eCommerce Product End -->

<!--AceCounter Plus eCommerce Buy Start -->
<script language='javascript'>
var _AceTM=(_AceTM||{});
_AceTM.Buy={
    bOrderNo:'', //주문번호(필수)
    bTotalPrice:'', //주문 총가격(필수)
    bPay:'',  //지불방법(ex : 무통장,신용카드 ,~~~)
    bItem:[], // 주문리스트(필수)
    bDeliveryPrice:'' //배송비
};
</script>
<!--AceCounter Plus eCommerce Buy End -->

<!--AceCounter Plus eCommerce Buy item Start -->
<script language='javascript'>
_AceTM.Buy.bItem.push({
    pCode:'',    //제품아이디
    pName:'',    //제품이름
    pQuantity:0, //제품수량 or 옵션수량
    pPrice:'',   //판매가
    oCode:'',    //옵션아이디
    oName:''     //옵션이름
});
</script>
<!--AceCounter Plus eCommerce Buy item End -->
```

# 4.2 제품상세 페이지 설정
공통 환경변수 설정 후, 해당하는 공통 환경변수에 대한 페이지 설정이 필요합니다.  
다운로드 된 파일의 samples 폴더 내에 위치한 제품상세 페이지 파일**(1-Product_Detail.txt)**을 참고하여 설정해주세요.  

```html
// 제품상세 페이지 제품정보 설정
<!--AceCounter Plus eCommerce Product Start -->
<script language='javascript'>
var _AceTM=(_AceTM||{});
_AceTM.Product={
        pCode:'prd123',  //제품아이디(필수)
        pName:'에이스크래커',  //제품이름(필수)
        pPrice:'6000',  //판매가(필수)
        pCategory:'과자', //제품 카테고리명(선택)
    pImageURl:'http://acecounter.com/img/prd/33.jpg',//제품이미지url 주소(필수)
        pLink:'http://acecounter.com/prdDetail?pno=33',//제품상세페이지 주소(필수)
    oItem:[]
};
</script>
<!--AceCounter Plus eCommerce Product End -->
```
```html
// 장바구니 & 바로구매 & 찜하기 액션처리
<a href="goOrder.html" onMouseDown="_AceTM.BuyNow(document.shop.cnt.value)">바로구매</a>
<a href="goCart.html" onMouseDown="_AceTM.AddCart(document.shop.cnt.value)">장바구니</a>
<a href="goWish.html" onMouseDown="_AceTM.WishList(document.shop.cnt.value)">찜하기</a>
```
**document.shop.cnt.value 는 담거나 구매하는 제품의 수량값이 들어갑니다.**

**장바구니에 담거나 구매할 제품 수량이 페이지 내 폼 변수에 따라 결정되는 경우는 폼변수를 설정해주셔야 합니다.**

# 4.3 구매완료 페이지 설정
환경변수 스크립트 설정 후, 해당하는 환경변수 스크립트에 대한 페이지설정이 필요합니다.  
다운로드 된 파일의 samples폴더 내에 위치한 구매완료 페이지 파일**(3-Buy-Finish.txt)**를 참고하여 설정해주세요.  

```html
// 주문정보에 대한 설정. 구매리스트 Loop 시작전에 설정해주세요.
<!--AceCounter Plus eCommerce Buy Start -->
<script language='javascript'>
var _AceTM=(_AceTM||{});
_AceTM.Buy={
    bOrderNo:'101010101', //주문번호(필수)
    bTotalPrice:'50000', //주문 총가격(필수)
    bPay:'무통장',  //지불방법(ex : 무통장,신용카드 ,~~~)
    bItem:[], // 주문리스트(필수)
    bDeliveryPrice:'3000' //배송비
};
</script>
<!--AceCounter Plus eCommerce Buy End -->

// 구매제품 상세 정보 설정 구매리스트 Loop 안에 설정해주세요.
<!--AceCounter Plus eCommerce Buy item Start -->
<script language='javascript'>
_AceTM.Buy.bItem.push({
    pCode:'13',  //제품아이디
    pName:'연필',      //제품이름
    pQuantity:1, //제품수량 or 옵션수량
    pPrice:'5000',   //판매가
    oCode:'',    //옵션아이디
    oName:''     //옵션이름
});
</script>
<!--AceCounter Plus eCommerce Buy item End -->
```

<br></br><br></br>

# 5. 기타 페이지 설정
기타 페이지 설정 방법입니다.

# 구성
* [5.1 SNS 공유 세팅 방법](./5.-%EA%B8%B0%ED%83%80-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#51-sns-%EA%B3%B5%EC%9C%A0-%EC%84%B8%ED%8C%85-%EB%B0%A9%EB%B2%95)
* [5.2 상품 후기 세팅 방법](./5.-%EA%B8%B0%ED%83%80-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#52-%EC%83%81%ED%92%88-%ED%9B%84%EA%B8%B0-%EC%84%B8%ED%8C%85-%EB%B0%A9%EB%B2%95)
* [5.3 링크 수집 설정 방법](./5.-%EA%B8%B0%ED%83%80-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#53-%EB%A7%81%ED%81%AC-%EC%88%98%EC%A7%91-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95)

# 5.1 SNS 공유 세팅 방법
![22](https://user-images.githubusercontent.com/17775325/42308126-a2bee796-806f-11e8-9a17-5f21624a3942.png)

```html
<a href="/front/php/snsLink.php?prdNo=8298" onMouseDown="_AceTM.SNS('트위터');">Twitter</a>
<a href="/front/php/snsLink.php?PrdNo=8298" onMouseDown="_AceTM.SNS('페이스북');">facebook</a>
```

**해당 SNS 링크 클릭시 마우스다운 이벤트에 `_AceTM.SNS(소셜명)`으로 세팅해주셔야 합니다.**


# 5.2 상품 후기 세팅 방법
![33](https://user-images.githubusercontent.com/17775325/42308320-291767aa-8070-11e8-9a29-a7171b4dc60e.png)

```html
<a href="/front/php/review.php?no=3333" onMouseDown="_AceTM.ReView('3333','평가',5);">저장</a>
```

**리뷰작성 페이지의 저장 버튼의 마우스다운 속성에 `_AceTM.ReView('상품코드','리뷰명',평점)`으로 세팅해주셔야 합니다.**

# 5.3 링크 수집 설정 방법
![44](https://user-images.githubusercontent.com/17775325/42308439-85da3f44-8070-11e8-8ec4-5950e63c147d.png)

```html
<a href="/front/product.php" onMouseDown="_AceTM.CustomerClick('제품소개');">제품소개</a>
```

**특정 링크 클릭을 사용자가 별도로 정의하여 수집하고 싶을때 `_AceTM.CustomerClick('제품소개')`으로 세팅해주셔야 합니다.**

<br></br><br></br>

# 6. 가상 페이지 설정
가상 페이지 설정 방법입니다.

> 가상페이지란?  
> 실제 수집 url이 아닌 고객이 설정한 임의의 페이지 이름으로 수집할 수 있도록 하는 방식입니다.

# 구성
* [6.1 _AceTM.PV 함수 설정이 필요한 경우](./6.-%EA%B0%80%EC%83%81%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#61-_acetmpv-%ED%95%A8%EC%88%98-%EC%84%A4%EC%A0%95%EC%9D%B4-%ED%95%84%EC%9A%94%ED%95%9C-%EA%B2%BD%EC%9A%B0)
* [6.2 _AceTM.PV 함수 정의](./6.-%EA%B0%80%EC%83%81%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#62-_acetmpv-%ED%95%A8%EC%88%98-%EC%A0%95%EC%9D%98)
* [6.3 _AceTM.PV 함수 적용 예제 - 링크클릭](./6.-%EA%B0%80%EC%83%81%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#63-_acetmpv-%ED%95%A8%EC%88%98-%EC%A0%81%EC%9A%A9-%EC%98%88%EC%A0%9C---%EB%A7%81%ED%81%AC%ED%81%B4%EB%A6%AD)
* [6.4 _AceTM.PV 함수 적용 예제 - Ajax](./6.-%EA%B0%80%EC%83%81%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#64-_acetmpv-%ED%95%A8%EC%88%98-%EC%A0%81%EC%9A%A9-%EC%98%88%EC%A0%9C---ajax)
* [6.5 _AceTM.PV 함수 적용 예제 - Flash](./6.-%EA%B0%80%EC%83%81%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95#65-_acetmpv-%ED%95%A8%EC%88%98-%EC%A0%81%EC%9A%A9-%EC%98%88%EC%A0%9C---flash)

# 6.1 _AceTM.PV 함수 설정이 필요한 경우
```
일반적인 페이지 이동으로 읽혀지지 않지만 방문자의 주요한 활동으로 집계의 필요성이 있을 때 
임의의 URL(가상페이지)을 할당하여 집계 할 수 있다.
```
![55](https://user-images.githubusercontent.com/17775325/42309032-70e5202a-8072-11e8-81b4-6551de9e4099.png)

* 모바일웹에서 `전화걸기`, `톡톡상담` 등 버튼클릭을 전환으로 분석하고자 할 때.

![66](https://user-images.githubusercontent.com/17775325/42309068-8a0381aa-8072-11e8-8e13-5ed24e1eea82.png)

* 상담신청이나 이벤트 신청 등을 분석하고 싶은데, 사이트 구조상 완료 또는 처리페이지가 없을 때.

# 6.2 _AceTM.PV 함수 정의
![77](https://user-images.githubusercontent.com/17775325/42309273-12ccc67c-8073-11e8-9c69-ac770eeb8b04.png)

1. _AceTM.PV() 함수는 `_AceTM.PV('/임의페이지이름')`으로 설정해야 합니다.(5.7 페이지 사례 참고)
2. 클릭 액션 발생 시 임의 페이지로 이름을 지정하여 분석하는 방식입니다.
3. Flash, Ajax와 같이 일반적인 페이지 이동으로 읽혀지지 않지만 집계의 필요성이 있을 경우, URL(페이지)를 임의로 할당하여 집계할 수 있습니다.
4. 설정된 임의 페이지는 모든 통계에서 페이지 URL로 적용되어 나타나며, **호출된 URL에 대한 페이지뷰가 발생**합니다.<br>
(단, 동일 브라우저에서 여러번 호출하면 페이지뷰는 증가하지만, 방문수는 그대로 유지됩니다.)
5. 임의 페이지 이름 설정 시, 확장자 없이 이름을 지정하여도 무관합니다.`ex)_AceTM.PV('/menu1');`
6. 호출 상황에 맞는 적절한 파라미터(인자값)를 URL에 포함하여 호출하면 동적페이지 설정을 통해 <br>
다양한 분석을 할수 있습니다. `ex)_AceTM.PV('/product?type=A');`
7. 특정 이벤트 클릭 액션이 수행될 때 **_AceTM.PV 함수 호출 후, 액션이 이루어져야 합니다.**
8. **분석스크립트가 설치된 후**에 _AceTM.PV함수를 적용해야 통계에 반영됩니다.
9. _AceTM.PV함수 적용 후 분석스크립트를 삭제하는 경우 정의되지 않은 함수가 호출되어 스크립트오류가 발생할 수 있습니다.<br>
따라서 **분석스크립트를 삭제하는 경우, 적용한 _AceTM.PV함수도 삭제**해야 합니다.

# 6.3 _AceTM.PV 함수 적용 예제 - 링크클릭
**_AceTM.PV('/임의페이지이름')으로 설정합니다.**
함수에 대한 인자 값은 `'/페이지이름'`과 같이 기준을 명시하여 전달하셔야 합니다.

```html
//적용전
<li class="banner_1"> 
   <a href="#" onclick="goBanner('1')"><img src="/images/banner_idear.png"/></a> 
</li> 
   <li class="banner_2"> 
   <a href="#" onclick="goBanner('2')"><img src="/images/banner_idear.png"/></a>    
</li>
```
```html
//적용후
<li class="banner_1">
   <a href="#" onclick="goBanner('1')" onMouseDown="javascript:_AceTM.PV('/event/banner_1.html');”>
   <img src="/images/banner_idear.png"/></a>
</li>
<li class="banner_2">
   <a href="#" onclick="goBanner('2')" onMouseDown="javascript:_AceTM.PV('/event/banner_2.html');">
   <img src="/images/banner_idear.png"/></a>
</li>

```

# 6.4 _AceTM.PV 함수 적용 예제 - Ajax
**_AceTM.PV('/임의페이지이름')으로 설정합니다.**
함수에 대한 인자 값은 `'/페이지이름'`으로 기준을 명시하여 전달하셔야 합니다.

```javascript
//적용전
function makeRequest() {
   $.ajax({
        type: "POST",
        url: "/processurl.php",
        data: data,
        success: onSuccesssFunction
    }); 
}
```
```javascript
//적용후 AjaxCall 이전에 PV함수 호출
function makeRequest() {
    try {
        _AceTM.PV('/processurl.php');
    } catch (e) {}

   $.ajax({
       type: "POST",
       url: "/processurl.php",
       data: data,
       success: onSuccesssFunction
   }); 
}
```

# 6.5 _AceTM.PV 함수 적용 예제 - Flash
**_AceTM.PV('/임의페이지이름')으로 설정합니다.**
`getURL` 이용하여 `javascript` 함수 호출

```javascript
//적용전 버튼액션스크립트
on (release) { 
    gotoAndPlay( _root.myscene._currentframe + 5); 
}
```
```javascript
//적용후 버튼액션스크립트
on (release) { 
    getURL( “javascript:_AceTM.PV(‘/write.php’)” ); 
    gotoAndPlay( _root.myscene._currentframe + 5); 
}   
```

<br></br><br></br>

# 7. SPA(Single Page Application) 환경 설정
SPA(Single Page Application) 환경 설정 가이드입니다.

# 구성
* [SPA(Single Page Application) 란?](./SPA(Single-Page-Application)-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95#spasingle-page-application-%EB%9E%80)
* [수집 시 주의사항](./SPA(Single-Page-Application)-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95#%EC%88%98%EC%A7%91-%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD)
    * [Web만 사용하는 경우](./SPA(Single-Page-Application)-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95#web%EB%A7%8C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B2%BD%EC%9A%B0)
    * [Hybrid 어플리케이션 사용의 경우](./SPA(Single-Page-Application)-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95#hybrid-%EC%96%B4%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EC%82%AC%EC%9A%A9%EC%9D%98-%EA%B2%BD%EC%9A%B0)

# SPA(Single Page Application) 란?
전통적인 MPA(Multi Page Application)방식은 페이지가 변경이나 새로고침이 일어날때 마다 서버로 부터 리소스를 전달 받아서 해석한 후 결과를 렌더링 하였습니다. 하지만 이러한 방식은 매번 페이지가 변경되는 시점이 인터넷 속도에 영향을 받기 때문에 UX에 있어 부정적인 경험을 낳게 하였습니다.

SPA는 단일 페이지로 구성된 형태를 말합니다.  
즉, 최초 리소스 요청에 전체페이지를 로딩하고 이후 데이터만 교체하여 페이지 변경없이 동작시키는 기법입니다.

현재 Vue JS, React JS 와 같은 라이브러리나 Angular JS, Ionic 프레임워크와 같은 도구들이 SPA의 구현을 돕고 있습니다.  

# 수집 시 주의사항
현재 AceCounter+ Hash(#)이벤트에 대한 핸들링은 현재 공식지원하지 않습니다.  

> 추가 개발중인 AceCounter+ 3.0 SDK에서 해당 기능을 지원예정입니다.

`만약 Hash(#) 이벤트를 사용하는 고객께서는 아래의 설정을 참조부탁드립니다.`


### Web만 사용하는 경우
Web만 사용 중이신 고객사이트는 `가상 페이지 설정`을 통하여 문제를 해결 할 수 있습니다.

Hash(#)로 인한 페이지 변경이 일어난 시점에 아래의 코드를 삽입해주시면 됩니다.
```javascript
_AceTM.pv("/변경 된 페이지 이름")
```

> 주의 : 앞에 Slush(/)를 반드시 붙여주셔야 합니다.  

자세한 사항은 아래 가이드를 참조해주세요.
* [가상 페이지 설정](./6.-%EA%B0%80%EC%83%81%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%A0%95)

### Hybrid 어플리케이션 사용의 경우
Hybrid 어플리케이션에 대하여 `iOS SDK`의 경우 Hash(#) 이벤트 수집을 지원하지 않습니다.  
하지만 `Android SDK` 는 해당 기능을 지원하고 있습니다. (기본설정)

해당 부분(iOS)에 대하여 Hash(#) 이벤트 로그 수집이 필요하신분은 고객센터를 통해 문의해주세요.  

* [사이트에서 1:1 문의하기](https://new.acecounter.com/common/front/svcCenter/inquiry)
* 고객센터 : 1544-5420 (업무시간 평일 09:30~18:00)