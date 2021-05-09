# Event Subscriptions

- 당신의 앱이 슬랙에서 이벤트의 알림을 구독할 수 있도록 합니다. (예를 들어 당신이 선택한 URL에서 유저가 reaction이나 file을 추가하는 경우)
- 우리는 이벤트가 일어날 때, HTTP POST 요청들을 이 URL에 보낼 것입니다. 당신이 이 URL에 들어가자마자 우리는 challenge 매개변수 요청을 보낼 것이고, 당신의 엔드포인트는 challenge value를 응답해야만 합니다.
- [페이로드(payload)](https://ko.wikipedia.org/wiki/페이로드_(컴퓨팅))는 사용에 있어서 전송되는 데이터를 뜻하며, **전송의 근본적인 목적이 되는 데이터**의 일부분이다.(전송되는 헤더와 메타 데이터와 같은 데이터는 제외)

## 봇 이벤트 구독

: App들은 이벤트들을 받기 위하여 bot events를 구독합니다. (한 채널에서 새로운 메세지들에 접근하는 것과 같은 이벤트). 당신이 한 이벤트를 추가할 때, 우리는 당신을 위해 필수적인 OAuth scope를 추가합니다.

## 유저를 대행 이벤트 구독

: 당신이 당신의 앱에서 권한을 받은 유저들과 관련된 이벤트들을 받기 원한다면, 당신이 한 이벤트를 추가할 때, 우리는 당신을 위해 필수적인 OAuth scope를 추가합니다.

## App unfurl domains

: 당신의 앱은 유저들이 links들을 도메인에 게시할 때(5개까지) 알림을 받을 수 있습니다. 이것은 `links:read scope`와 `link_shared event` 구독을 요구합니다.

# reference
- Event Subscription 사용 예제
: [슬랙 챗봇 만들기 [협업 메신저 끝판왕 슬랙(Slack) 7강]](https://ndb796.tistory.com/201)