# 헬시어라운드 · 라이프스타일 건강체크

USANA 라이프스타일 건강체크(50문항 · 10개 시스템)를 고객이 휴대폰에서 바로 할 수 있는 웹페이지입니다.
GitHub Pages로 배포되며, 결과 화면이 뜨는 순간 입력한 기본정보와 체크한 문항이
구글 폼(`LIFE STYLE 건강체크 그래프`)으로 자동 전송됩니다. 폼에 연결된 구글 시트와
고객 관리 차트에 그대로 쌓입니다.

- 주소: https://grimgr94.github.io/healthyaround-check/
- 1:1 상담: https://open.kakao.com/o/shcCOX0i
- 제품 보기: https://www.usana.com/r/healthyaround

## 참고

- 고객이 입력한 개인정보는 `localStorage`에 남기지 않고, 탭이 열려 있는 동안만 `sessionStorage`에 둡니다.
- 자동 전송은 같은 세션에서 한 번만 일어납니다(`hc.tmp.submitted` 플래그).
- 폼 전송이 실패하면 결과 화면에 '다시 보내기' 버튼이 나타납니다.
