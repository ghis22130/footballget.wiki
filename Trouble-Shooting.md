# 개발 트러불 슈팅 일지

## 두개의 Publisher 처리 [#1](https://github.com/ghis22130/footballget/issues/1)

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

## Widget Refresh의 시간은? [#2](https://github.com/ghis22130/footballget/issues/2)

Widget의 Refresh 담당은 Provider가 주체하고있다.

가장 중요한점은 Refresh에 대한 시간을 내가 설정해놨다고 해도 iOS는 정확한 시간을 지키지 않는다...

즉 내가 1분 마다 Refresh해줘! 라고 요청을해도 빠딲빠딲 1분마다 화면이 refresh 되지는 않는다!


```swift
func getTimeline( for configuration: ConfigurationIntent, in context: Context, completion: @escaping (Timeline<NextMatchUpEntry>) -> Void ) 
```

위 함수에서 TimeLine을 completion에 담아주는데 TimeLine은 Entry의 정보와 Refresh 할 시간에 대한 policy를 정의하고있다.

```swift
Timeline(entries: [NextMatchUpEntry.snapshot], policy: .after(refreshDate)) // <- refreshDate는 Date 자료형이다.
```

policy에는 3가지 정책이 존재한다.
- atEnd
- after
- never

### atEnd

미리 정의된 타임라인의 시간들이 모두 진행되고 마지막 타임라인이 끝났을 때 새로운 TimeLine에 대한 정책을 요구한다.

<img src = "https://docs-assets.developer.apple.com/published/2971813b6a098a34d134a04e38a50b83/11800/WidgetKit-Timeline-At-End@2x.png" width = "40%">

한시간 단위의 타임라인이 총 4개가 사전에 정의되었고 4시간 째 타임라인이 끝나면 다시 새로운 타임라인을 요구하게 된다.

```swift
    func getTimeline(for configuration: ConfigurationIntent, in context: Context, completion: @escaping (Timeline<Entry>) -> ()) {
        var entries: [SimpleEntry] = []

        // Generate a timeline consisting of five entries an hour apart, starting from the current date.
        let currentDate = Date()
        for hourOffset in 0 ..< 5 {
            let entryDate = Calendar.current.date(byAdding: .hour, value: hourOffset, to: currentDate)!
            let entry = SimpleEntry(date: entryDate, configuration: configuration)
            entries.append(entry)
        }

        let timeline = Timeline(entries: entries, policy: .atEnd)
        completion(timeline)
    }
```
[entry0, entry1, entry2, entry3, entry4]와 같이 1시간씩 차이가나는 Date를 가지고 있는 entry들을 넘겨준다.
atEnd를 이용해서 5분 뒤에 한번만 refresh 해주기 위해

```swift 
func getTimeline(for configuration: ConfigurationIntent, in context: Context, completion: @escaping (Timeline<Entry>) -> ()) {
    let date = Calendar.current.date(byAdding: .minute, value: 5, to: Date()) ?? Date()
        
    let entry = SimpleEntry(date: date, configuration: configuration)
    let timeline = Timeline(entries: [entry], policy: .atEnd)
    
    completion(timeline)
}
```
위와 같이 코드를 작성하였는데 기대와 달리 바로 refresh가 된다.

그 이유는 내 생각에는 비교가 되는 기준을 잡지 못한 것 같다. 그래서 생각해낸 고안은

```swift
func getTimeline(for configuration: ConfigurationIntent, in context: Context, completion: @escaping (Timeline<Entry>) -> ()) {
    let date = Calendar.current.date(byAdding: .minute, value: 5, to: Date()) ?? Date()
    
    
    let entry1 = SimpleEntry(date: Date(), configuration: configuration)
    let entry2 = SimpleEntry(date: date, configuration: configuration)
    let timeline = Timeline(entries: [entry1, entry2], policy: .atEnd)
    
    completion(timeline)
}
```
와 같이 기준점과 원하는 시간에 대한 정보를 모두 주면 코드는 원하는대로 동작한다.

### after

atEnd 설명에서 마지막 예제 같이 `내가 원하는 시간에 한번` 을 구현할 수 있지만 기준점과 차이점을 새로 정의해야한다.

after는 그렇지 않고 원하는 시간만 입력하면 된다.

<img src = "https://docs-assets.developer.apple.com/published/213aa7307c9285983f452058dce9eebe/11800/WidgetKit-Timeline-After-Date@2x.png" width = "40%" >

나는 after가 동작하는지 확인 하기 위해서 1분마다 refresh 하게 해놓고 방법에 대해서 여러가지를 고안해 보았다.

시도한 뻘짓을 나열하려면 너무 많고 부끄럽지만 결국 얻은 결론은 
> 1분마다는 refresh 안할거지롱~!

이라는 답변인것 같다. 🥲

실제로 1분이 아니라 5분으로 늘려주면 정상적으로 작동하는 코드들이였는데 1분이 안된다고 계속 뜯어고치고 있던 것..

### 본론
never는 그냥 refresh 하지 않게다는 거니 자세한 설명은 패스 하도록 하고

이제부터 트러블 슈팅의 본론. 너무 길었다..

TimeLine 설계에 대해서 계속 고민했었는데 그 이유는 몇 분뒤, 몇 시간 뒤 이런식으로 밖에 시간이 지정이 되지 않는 줄 알았다. 

하지만 서비스 특성상 다음 경기가 지나기 전까지는 (아직까지는 날짜 변화에 대한 서비스가 없기때문에) 다시 Refresh 하지 않아도 되기 때문에 잦은 Refresh는

불필요한 서버 요청도 생기게 되기 때문이다. 

때문에 다음경기가 지나면 `1번` 하는게 효율적이고 맞는 방법이라 생각해서 고민을 했다.

해답을 찾는 과정은 매우 길었지만 답은 매우 간단했다.

서버로부터 받아오는 NextMatchUp에 들어있는 `gameDate: Date` 를 after에 넣어줌으로써 서버요청의 부담을 줄일 수 있었다. 

## Async Image Download [#3](https://github.com/ghis22130/footballget/issues/3)

이게 왜 트러블 슈팅이냐하면..

Widget은 View에 대해서 async한 업데이트를 지원하지 않는다.

그럼 어떻게 해?...

> sync하게 다운 받거나 provider에서 다운받고 entry 넘기세요~

애플 개발자의 조언이다ㅎ

기존에는 sync하게 view에서 다운 받고 있었지만 이미지 두개를 순서대로 다운받고 뷰를 출력하자니 느렸다.

그래서 provider 단에서 다운받기로 결정했다.

여기서 기존 data 구조를 손봤고 entry가 뷰에 대한 정보를 가지고 있게 바꿔 주었다.

entry가 UIImage를 가지고 있는게 썩 마음에 들지 않아 data를 가지고 있게끔 하고 싶었지만.. 캐싱도 하고 싶어 UIImage를 가지고 있게 했다. 왜냐하면 캐싱기능도 구현할 수 있지만 Kingfisher를 이용하여 조금 더 캐싱을 잘 하고 싶은 욕심도 있었기 때문이다..

`KinfisherManager.shared.retreive`를 활용해서 이미지를 다운 받으면 completion에서 PassthroughSubject에게 send하는식으로 비동기 흐름을 구상해서 해결 할 수 있었다.


