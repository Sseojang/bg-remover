# 배경 지우개

사진을 올리면 배경을 지워 투명 PNG로 만들어 주는 한 장짜리 웹 페이지입니다.
사진은 서버로 보내지 않고 브라우저 안에서만 처리합니다.

- 파일은 `index.html` 하나뿐이고 빌드가 없습니다.
- 점검: 주소 끝에 `?selftest`를 붙여 열면 창 제목에 PASS/FAIL이 뜹니다.
- 배경 제거 엔진은 [@imgly/background-removal](https://github.com/imgly/background-removal-js)(AGPL-3.0)이며, 이 저장소의 코드도 AGPL-3.0으로 공개합니다.
