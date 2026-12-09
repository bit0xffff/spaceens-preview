# SpaceENS 홈페이지 미리보기

SpaceENS의 흰색·녹색 디자인 시안입니다. 레이다앤스페이스와 분리된 저장소에서 관리하고 배포합니다.

## 실행

Node.js 26에서 `npm ci` 후 `npm run dev`로 로컬 미리보기를 엽니다. 배포용 빌드는 `npm run build`로 만듭니다.

## 내용 수정

- 메인 문구, 회사 정보, 연혁, 주요 사업과 협력 기관은 [src/site-text.json](src/site-text.json)에서 편집합니다.
- 제품 모델, 사양, 데이터시트는 [src/productLibrary.ts](src/productLibrary.ts)와 [public/datasheets](public/datasheets)에서 관리합니다.
- 디자인 스타일은 [src/CompanySite.css](src/CompanySite.css)에서 관리합니다.

초기 시안의 사업 정보, 연락처, 제품 및 자료는 레이다앤스페이스 미리보기에서 가져왔습니다.

## 배포

`main`에 푸시하면 GitHub Actions가 [SpaceENS 미리보기](https://bit0xffff.github.io/spaceens-preview/)를 갱신합니다.
