Welcome to the ChaBak__Server wiki!

API 명세서

### BASE URL : http://15.164.62.195:3000

* [`완료된 API` - 완료된 API](완료된API)

## user
* [`/auth/login` - 로그인](로그인)
* [`/auth/signup` - 회원가입](회원가입)
* [`/auth/signup/check?id={id}` - 아이디 중복확인](중복확인)
   
  
## place
* [`/place/register` - 차박 여행지 등록(장소 등록용)](차박여행지등록)
* [`/place/list` - 차박 여행지 리스트 조회](리스트조회)
* [`/place/like` - 차박 여행지 찜 조회](찜조회)
* [`/place/like` - 차박 여행지 좋아요](좋아요관련)
* [`/place/like` - 차박 여행지 좋아요 취소](좋아요취소관련)
* [`/place/detail/:placeIdx` - 차박 여행지 상세 조회](상세조회)

## review
* [`/review/:placeIdx` - 차박 여행지 등록(장소 등록용)](차박여행지등록)
* [`/review/like` - 차박 여행지 리스트 조회](리스트조회)
* [`/review/like` - 차박 여행지 찜 조회](찜조회)
* [`/review/` - 차박 여행지 좋아요](좋아요관련)

