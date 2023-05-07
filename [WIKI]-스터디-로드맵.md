> ℹ️ 팀 프로젝트 요약
>
> - (전체적인 요약) 기획 및 설계만 잘되어있다면, API 문서, Swagger, Figma 모두 잘 되어있다면 구현 자체는 오래 걸리지 않는다.
> - 현재 참여 인원 : 6명,
>    - 프론트 3명
>    - 백엔드 3명
> - 팀이 추구하는 방향 : (지정 필요) 
> - 팀이 팀 다울 수 있는 조건
>   - 주 5일 이상 풀타임(약 8h) 참여 가능하신 분 (온/오프라인)
>   - 불만, 개선사항 솔직한 의견 이야기 잘 할 수 있는 사람.
>   - 같이 학습부터 설계 및 구현을 함께할 사람을 찾는다.
>   - 깃헙으로 프로젝트를 배워 나간다는 점을 인지하고 적극적으로 프로젝트 관리를 해볼 사람들.

# 학습 로드맵
- 본 로드맵은 임시 입니다. 바뀔 수 있으며, 선행 조사를 통해 알게된 사실들에 대한 내용을 정리해서 담아 놓은 것입니다. 

## 공통과정 
- Do it! HTML, CSS, JS + Java 교재 : 매우 심플하게 해당 언어들의 특징들을 소개하고, 필수로 익혀야할 내용들만 담은 교재. 앞부분을 빠르게 훑어서 웹의 기초를 학습한다. 
- [CSS frog](https://flexboxfroggy.com/) : CSS를 개구리 게임으로 이해할 수 있는 사이트
- [Modern javascript tutorial](https://ko.javascript.info/) : 학습 보조 및 wiki 대용으로 쓸 수 있음. 왠만한 내용은 확인이 가능하다. 
- [TypeScript Handbook](https://www.typescriptlang.org/ko/docs/handbook/intro.html) : 타입스크립트에 익숙해지기 위한 학습 도구
- [코딩앙마 - 타입스크립트 기초 강좌](https://www.youtube.com/watch?v=5oGAkQsGWkc&list=PLZKTXPmaJk8KhKQ_BILr1JKCJbR0EGlx0) : 타입스크립트 감잡기용 인강

## 프론트앤드 
- Modern JavaScript tutorial : 파트 2 ~ BOM, DOM 에 대한 이해
- 프레임 워크 결정이 필요 : [2023년에 사용할 10가지 인기 있는 프론트엔드 프레임워크](https://appmaster.io/ko/blog/ingi-issneun-peuronteuendeu-peureimweokeu)
- [제로초 React 강의](https://www.zerocho.com/) : 프레임워크는 공식문서보다 강의를 추천합니다. 제로초 많이 추천하시더라구요

## 백앤드
- [NestJS](https://docs.nestjs.com/) : 공식 가이드 문서 
- [NestJS + docker 로 배포하기](https://www.youtube.com/watch?v=Dr4OXDLGsmI) : 참고용 
- [NestJS tutorial series](https://www.youtube.com/watch?v=xzu3QXwo1BU&list=PL_cUvD4qzbkw-phjGK2qq0nQiG6gw1cKK) : 영어 버전 그러나 내용은 괜찮아 보임
- [NestJS 블로그](https://wanago.io/2020/05/11/nestjs-api-controllers-routing-module/) : 잘 설명되어있는 블로그, 타 팀은 로그인 구현할 때 많이 참조함
- [swagger](https://swagger.io/) : API 문서 자동화 도구, 프론트엔드와의 협업을 위한 도구, https://swagger.io/specification 에서 필요한 것 검색
- [docker docs](https://docs.docker.com/) : 도커 참고용 문서
- [nginx docs](https://docs.nginx.com/) : nginx 참고용 문서

# 학습 방법
1. 학습의 방식이나 학습의 흐름은 본인의 호불호의 영역입니다. 
2. 그러나 학습이 마친 날, 반드시 본인의 `맞상대`에게 내용을 설명하고, 충분히 이해가 되도록 해야 합니다.
  - **맞상대** : 프론트-백앤드 상호 이해를 높이기 위해 1:1로 학습에 대해 검증해주는 대상. 프론트는 백에게, 백은 프론트에게 학습 기간 동안에 학습 내용을 설명해줍니다. 
3. 학습하지 못한 부분은 본인이 채우는 것입니다. 도움을 드리고, 백업을 하지만 미루어진 부분은 본인이 책임지고 채우는 것은 핵심중의 핵심입니다. 


# 학습 흐름 및 최종 목표 
## 프로젝트 목표 
1. 프론트와 백의 영역에 대한 개괄적인 이해도를 높인다. 
2. 자바스크립트에서 나아가 타입스크립트의 활용 방식을 숙지한다. 
3. 실제 프로젝트 런칭을 고려한 문서화를 고려한 개발(문서화, 유지보수성)을 진행하자. 

## 전체 협업 총 정리
1. 공통과정 학습, 학습 점검을 통해 지속적으로 본인의 이해도 검증 
2. 개별과정 학습, 맞상대와 항상 학습의 결과를 공유하고 상호 이해도를 높인다.
3. 데모 만들기 : 
   - 각 파트에 대해 일정 기능에 대해 아주 기본적인 것들을 구현해보는 것
   - 해당 부분은 융통성있게 진행합니다. (가능한 선에서, 짧고 명확하게) 
4. 설계 및 기획 : 
   1. 전체 기능 구상 & 기술 검증(프론트 & 백)
   2. 전체 로직 구상(프론트 & 백)
   3. 디자인 관련 기획(프론트)
   4. DB 디자인 기획(백)
   5. 데이터 설계(프론트 & 백) 
   6. API 문서화 및 이용 방식 확정(프론트 & 백)
5. ft_transcendance 작업 
  - 1차 작업 마무리 
  - 프로젝트 방법론 활용한 피드백 & 디버깅
  - 마무리
