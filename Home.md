Welcome to the ChaBak__Server wiki!

API 명세서

### BASE URL : http://15.164.62.195:3000

* [`완료된 API` - 완료된 API](완료된API)

## user
* [`/auth/login` - 로그인](로그인)
* [`/auth/signup` - 회원가입](회원가입)
* [`/auth/signup/check?id={id}` - 아이디 중복확인](중복확인)
   
  
## place
* [`/place/list` - 차박 여행지 리스트 조회](여행지리스트조회)
* [`/place/like` - 차박 여행지 찜 조회](찜조회)
* [`/place/like` - 차박 여행지 좋아요](여행지좋아요관련)
* [`/place/like` - 차박 여행지 좋아요 취소](여행지좋아요취소관련)
* [`/place/detail/:placeIdx` - 차박 여행지 상세 조회](상세조회)

## review
* [`/review/:placeIdx?order={order}` - 차박 여행지 리뷰 리스트 조회](리뷰리스트조회)
* [`/review/like` - 리뷰 좋아요](리뷰좋아요관련)
* [`/review/like` - 리뷰 좋아요 취소](리뷰좋아요취소관련)
* [`/review/write` - 리뷰 작성](리뷰작성)

## mypage
* [`/mypage` - 마이 페이지 조회](마이페이지조회)

## home
* [`/home` - 홈 조회](홈조회)

## register
* [`/register/place` - 여행지 등록용](여행지등록용)
* [`/register/category` - 카테고리 등록용](카테고리등록용)

## report
* [`/report` - 사용자 여행지 제보용](사용자여행지제보용)

