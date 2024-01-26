## 만들어야 할 기능 목록
1. 로그인 기능
- 1.1 사용자는 로그인을 할 수 있다.
 - /user/login/kakao
 - /user/login/google
- 1.2 자신의 배지 목록을 조회할 수 있다.
- 1.3 목표까지 남은 일 수를 확인할 수 있다.
- 1.4 다음 배지 레벨까지 스트릭이 몇 일 남은지 확인할 수 있다.
2. 습관 생성 기능
- 2.1 현재 만들고 싶은 습관을 생성한다.
 - post : /habit
- 2.2 습관 목록을 조회할 수 있다.
 - get : /habit
 - get : /habit/{habitIndex}
- 2.3 습관을 삭제할 수 있다.
 - delete : /habit/{habitIndex}
- 2.4 습관을 수행했으면 체크를 할 수 있다.
 - post : /habit/streak
- 2.5 만약에 습관을 수행하지 않았다면, 그날 하지 못한 이유에 대해 적을 수 있다.
- 2.6 해당 습관을 가지고 있는 다른 사람들은 어떤 습관들을 가지고 있는지 추천 받을 수 있다.
 - get : /recommend
- 2.7 사용자의 습관에 대한 대시 보드를 제공한다.
 - get : /habit/preview
- 2.8 해당 습관을 연속으로 몇 일 수행했는지에 대한 스트릭을 제공한다.
 - get : /habit/streak
- 2.9 성취 배지 및 보상 시스템을 제공한다.
-- 2.9.1 특정 목표를 달성하거나 연속적으로 습관을 유지할 때 배지나 가상 보상을 제공하여 사용자를 동기 부여합니다.
 - post : /reward
- 2.10 사용자는 습관에 대한 목표 설정를 설정할 수 있다.
-- 2.10.1 사용자가 습관 관련 목표를 설정하고, 이를 달성했을 때 축하 메시지를 보낸다.
 - post : /goal
3. chat-gpt4 gpts
- 3.1 23시 전에 습관을 수행하지 않았다면, 알림을 보낸다(이건 default고 사용자가 설정할 수 있도록 한다.) 
 - get : /coach/alarm
- 3.2 습관을 수행하라는 알림을 보낸다.(사용자가 원하는 시간대를 설정한다.)
- 3.3 주간 월간 보고서를 보내준다.
-- 3.3.1 보고서에는 통계, 동기부여, 통찰력 및 개선 사항을 포함한다.
 - get : /coach/report
- 3.4 사용자의 성향과 목표를 기반으로 맞춤형 습관을 추천한다.
-- 3.4.1 사용자의 선호, 과거의 습관 성공/실패 기록, 생활 방식 등을 기반으로 개인화된 습관을 추천한다.
 - /coach/recommend



## API
Explain API.

- **URL**: `/endpoint1`
- **Method**: `GET`
- **Description**: Brief description of the endpoint.
- **Request Parameters**: 
    - `param1` (type) - Description
    - `param2` (type, optional) - Description
- **Response**:
    - `field1` (type) - Description
    - `field2` (type) - Description

#### Request Example
```markdown
POST /endpoint2
Headers: Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
Body: {
    "field1": "value1",
    "field2": "value2"
}
```

#### Respose Example
```markdown
201 Created
{
    "field1": "value1",
    "field2": "value2"
}
```