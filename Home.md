AceCounter+ Script는 javascript 기반의 로그분석 서비스 입니다.  
웹페이지에 공통스크립트 노출만으로 쉽게 분석 결과를 모니터링 할 수 있습니다.
> 주의 :  
> AceCounter+ 스크립트가 설치 되어 있는 페이지만 분석/수집이 가능합니다.  
> 분석하고자 하는 사이트의 전체 페이지에 분석스크립트가 삽입될 수 있도록 설정해야 합니다.

# 알림 (AceCounter+ 서비스 종료)
* 서비스 종료 일정
 1. 2020년 10월 15일 (목) : 신규 가입 및 서비스 추가, 연장 요근 결제 제한 
   (서비스 추가: 서비스 추가(사이트 / 모바일앱 분석), 뷰필터 추가, 통합 리포트 생성 신청 까지 모두 포함 됩니다.) 

 2. 2020년 12월 31일 (목) : 에이스 카운터+ 서비스 종료 
   
   [서비스 종료 공지 참조](https://new.acecounter.com/common/front/svcCenter/notice/detail?category=all&board_kind_cd=100&post_no=337) 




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

# 기본 설치 가이드
분석을 위한 솔루션의 웹페이지에 `공통스크립트`를 노출합니다.  
* [공통스크립트 설치 방법](./2.-공통스크립트-설치)

# 상세 설정 가이드
추가 환경변수 설정을 통하여 좀더 상세한 분석 결과를 경험해보세요.
* [기능별 환경변수 설정 방법](./3.-%EA%B8%B0%EB%8A%A5%EB%B3%84-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95)
* [상품 환경변수 설정 방법](./4.-%EC%83%81%ED%92%88-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95)

## FAQ
* [데이터 수집이 정상적으로 이루어지는지 확인하고 싶습니다.](./FAQ#q1--%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%98%EC%A7%91%EC%9D%B4-%EC%A0%95%EC%83%81%EC%A0%81%EC%9C%BC%EB%A1%9C-%EC%9D%B4%EB%A3%A8%EC%96%B4%EC%A7%80%EB%8A%94%EC%A7%80-%ED%99%95%EC%9D%B8%ED%95%98%EA%B3%A0-%EC%8B%B6%EC%8A%B5%EB%8B%88%EB%8B%A4)
* [환경변수를 반드시 상단에 위치 시키는 이유는 무엇인가요?](./FAQ#q2--%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98%EB%A5%BC-%EB%B0%98%EB%93%9C%EC%8B%9C-%EC%83%81%EB%8B%A8%EC%97%90-%EC%9C%84%EC%B9%98-%EC%8B%9C%ED%82%A4%EB%8A%94-%EC%9D%B4%EC%9C%A0%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)
* [일부 페이지만 분석 결과를 받고 싶은데 전체 분석과 차이가 있을까요?](./FAQ#q3--%EC%9D%BC%EB%B6%80-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%A7%8C-%EB%B6%84%EC%84%9D-%EA%B2%B0%EA%B3%BC%EB%A5%BC-%EB%B0%9B%EA%B3%A0-%EC%8B%B6%EC%9D%80%EB%8D%B0-%EC%A0%84%EC%B2%B4-%EB%B6%84%EC%84%9D%EA%B3%BC-%EC%B0%A8%EC%9D%B4%EA%B0%80-%EC%9E%88%EC%9D%84%EA%B9%8C%EC%9A%94)