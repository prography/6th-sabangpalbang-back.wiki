### API 명세서

BASE URL : EC2Co-EcsEl-MZWWF8VJ5HJB-108490878.ap-northeast-2.elb.amazonaws.com:3000

#### 칵테일 관련
* [`/cocktails` - 칵테일 리스트 조회](칵테일리스트조회)
* [`/cocktails/:cocktailIdx` - 칵테일 상세조회](칵테일상세조회)
* [`/cocktails/random` - 칵테일 랜덤 조회](칵테일랜덤조회)
* [`/tags` - 태그 리스트 조회](태그리스트조회)
* [`/bases` - 베이스 전체 리스트 조회](베이스리스트조회)
* [`/abvs` - 도수별 리스트 조회](도수별리스트조회)
* [`/flavors` - 맛 리스트 조회](맛리스트조회)

#### 유저 관련 (`/users`)
* [카카오 로그인 or 회원가입](로그인-회원가입)
* [`/reviews` - 리뷰 작성](리뷰작성)
* [`/reviews` - 리뷰 조회](리뷰조회)
* [`/reviews/:reviewIdx` - 리뷰 삭제](리뷰삭제)
* [`/likes` - 즐겨찾기 등록 / 삭제](즐겨찾기등록삭제)
* [`/likes` - 즐겨찾기 조회](즐겨찾기조회)