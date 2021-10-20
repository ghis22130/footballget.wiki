# API 문서 정리

기반 [https://www.api-football.com/]()

## TimeZone
https://api-football-v1.p.rapidapi.com/v3/timezone

: parameter에 원하는 시간을 설정할 수 있는 리스트를 받아 온다. 

## Fixtures

https://api-football-v1.p.rapidapi.com/v3/fixtures

원하는 팀의 다음 경기 정보와 일정을 받아온다.

**Params**

|key|value| 
|---|---|
| timezon | Asia/seoul |
| season | 2021 |
| team | 33 |
| next | 1 | 

## Teams

https://api-football-v1.p.rapidapi.com/v3/teams

해당 시즌, 해당 리그의 속해있는 팀들의 정보를 가져온다.

**Params**

| key | value |
| --- | --- |
| league | 39 |
| season | 2021 |

## Standings

https://api-football-v1.p.rapidapi.com/v3/standings

해당 시즌, 해당 리그, 해당 팀의 순위를 받아올 수 있다.

**Params** 

| key | value |
| --- | --- |
| season | 2021 |
| league | 39 |
| team | 33 |