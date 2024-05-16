## ⚙️ R&R 분배

![User Flow](https://github.com/Codeit-FE3-Part4-team1-Final/Mogazoa/assets/122016324/ecedc7e2-072c-46f5-b6fe-672f1854774a)


### 📄 송상훈 (메인페이지, 로그인/회원가입 페이지)

- UX/UI 개선을 위한 메인페이지 제작

### 📄 이시열 (프로필 페이지)

- 유저 프로필 페이지 SSR 적용
- useMutation을 이용하여 유저 팔로우/팔로우 취소 기능 구현
- react-hook-form을 이용하여 유저 프로필 정보 수정 기능 구현
- useInfiniteQuery를 이용하여 유저 프로필 내 상품 목록 무한 스크롤 기능 구현
- server action을 이용하여 로그아웃 기능 구현

### 📄 조성경 (상품 상세 페이지)

- 카카오톡 공유, 찜, url 복사 기능
- 상품 정보 배열에 저장해 각각 카드 컴포넌트로 구현
- server action을 이용하여 상품 추가 및 삭제 기능 구현
- TopScroll 컴포넌트로 맨 위로 이동

### 📄 이재명 (비교하기 페이지)

- 상품 별 좋아요, 찜, 리뷰에 대한 상품 비교 기능
- localStorage에 저장한 상품 값 변경할 때마다 업데이트(상품 유지)
- 상품이 이미 등록되어있다면 비교 모달이 교체 모달로 변경
- 승리 상품 카드 컴포넌트로 자세히 보여주기

<br /><br />

## ⛓️ 공통
- Zustand를 이용한 모달창의 전역 상태 관리
- 카카오톡 간편 회원가입/로그인/공유 기능 구현
- react-query를 이용한 API 호츌
- nprogress 라이브러리를 이용한 페이지 렌더링 상태 구현
- 상품 추가 및 수정 모달
- scss 변수 분리(globals/main/mixins)