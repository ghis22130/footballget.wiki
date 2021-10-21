# 개발 트러불 슈팅 일지

## 두개의 Publisher 처리

NextMatchUpData 를 만들기 위해서는 두개의 Task가 필요하며 두개의 Publisher가 생성되게 된다.

클럽의 다음 Fixture을 가져오기 위한 Publisher
```swift
NextMatchUpTaks().perform(requst: NextMatchUpRequest(id: "")) // AnyPublisher<NextMatchUpResponseData, Error>
```

해당 클럽에대한 순위는 다른 리퀘스트가 필요하하다.. 그래서 또다른 Publisher
```swift
ClubRankTask().perform(request: ClubRankRequest(team: "", club: "")))  // AnyPublisher<ClubRankResponserData, Error>
```

두개의 Publisher가 <u>모두 수행됐을때</u> 화면에 출력해주고 싶기 때문에 두퍼플리셔를
`combineLatest` 메소드로 묶어준다.

```swift
let rankRequest = ClubRankRequest(league: league.id, club: clubID) 

let rankPublisher = ClubRankTask().perform(rankRequest)
        
let nextMatchUpRequest = NextMatchUpRequest(clubID)
        
NextMatchUpTask().perform(nextMatchUpRequest)
                 .combineLatest(rankPublisher).sink {
                       //   ....    //
}

```

## Widget Refresh의 시간은?