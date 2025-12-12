
<html>
<body>

***

<h3>Path</h3>

`/api/share/link`

<h3>Method</h3>

`POST`

<h3>Request Header</h3>

key | 설명 | value 타입 | Nullable | 옵션 
-- | -- | -- | -- | -- |
Authorization | 인증 토큰 | Bearer {token} | NN |  |

<h3>Request Body</h3>

key | 설명 | value 타입 | Nullable | 옵션 
-- | -- | -- | -- | -- |
fileId | 파일 번호 | int | NN |  |
pin | PIN 번호 | int (optional) | NULL | 4자리 숫자 |
expires | 공유 기한 | string | NN | 1h, 24h, 7d 선택 / 기본값 : 24h |

<h3>Response</h3>

> **Success (201 Created)**

~~~json
{
	"success" : true,
	"message" : "링크가 생성되었습니다."
	"data" : {
		"shareUuid" : "d91a8e23-xxxx-xxxx",
		"url" : "https://securedoc.com/s/d91a8e23-xxxx-xxxx",
		"isPinProtected" : true,
		"expireDate" : "2025-12-02T10:00:00Z"
	}
}
~~~

<br>

> **Bad Request (400)**

① PIN 형식 오류
~~~
{
  "error_code": "INVALID_PIN_NUMBER",
  "message": "PIN은 4자리 숫자여야 합니다."
}
~~~

② 다운로드 기한 누락
~~~
{
  "error_code": "EXPIRES_REQUIRED",
  "message": "공유 기한을 선택해주세요."
}
~~~
> 공유 기한에 대한 보충 설명 추가

- 공유 기한이란, 파일 공유 후 공유 받은 상대방이 열람/다운로드할 수 있는 기간을 말함.

`[EX] 24시간 선택 시, 24시간 이후 열람/다운로드 불가`

- 라디오 버튼으로 1시간, 24시간, 7일 세 가지 버튼 제공 (24시간을 기본값으로 설정)

<br>

> **Unauthorized (401)**

① 토큰 없음
~~~
{
  "error_code": "TOKEN_MISSING",
  "message": "인증 토큰이 제공되지 않았습니다."
}
~~~

② 유효하지 않은 토큰
~~~
{
  "error_code": "INVALID_TOKEN",
  "message": "유효하지 않은 인증 토큰입니다."
}
~~~

③ 만료된 토큰
~~~
{
  "error_code": "TOKEN_EXPIRED",
  "message": "인증 토큰이 만료되었습니다."
}
~~~

<br>

> **Forbidden (403)**

권한 없음 (소유자만 공유 가능)
~~~
{
  "error_code": "PERMISSION_DENIED",
  "message": "공유 권한이 없습니다."
}
~~~

<br>

> **Not Found (404)**

① 파일 없음

~~~
{
  "error_code": "FILE_NOT_FOUND",
  "message": "파일을 찾을 수 없습니다."
}
~~~

<br>

> **Server Error (500)**
~~~
{
    “error” : “INTERNAL SERVER ERROR”
}
~~~

<h3>추가 요청 사항</h3>

> 파일 공유

- 공유 권한 : 파일 소유자

- 삭제된 파일 공유 불가

- 공유 기한 : 1시간, 24시간(기본값), 7일 중 하나를 반드시 선택 (라디오 버튼)

<br>

> [file_share_link] Table

- id, fileId, userId, shareUuid, pin(Optional), expireDate, isActive 저장

<br>

> [audit_logs] Table

- action : `share_link`

- userId, fileId 기록

</body>
</html>
