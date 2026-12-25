# 이벤트 기반 아키텍처

이벤트 기반 아키텍처 _event-driven-architecture_ (EDA)는 확장성과 성능이 뛰어나기로 잘 알려진 분산 및 비동기 아키텍처 스타일이다. 이 아키텍처는 이벤트
생상자와 소비자 간의 상호작용을 기반으로 한다. 생산자는 상태 변화나 발생을 반영하는 이벤트를 생성하고 소비자는 이러한 이벤트를 수신해 거의 실시간으로 대응한다.Kafka와
RabbitMQ가 바로 이벤트 기반 아키텍처를 활용한 대표적인 기술이다.

이벤트 기반 아키텍처는 반응성이 뛰어나고 확장 가능하며 유연한 애플리케이션을 개발하는 데 다양한 이점을 제공한다.

- **구성 요소 분리**: EDA는 이벤트 생산자와 소비자 간의 느슨한 결합을 촉진해 유연성을 향상하고 시스템을 더 쉽게 유지보수하고 확장할 수 있도록 한다.
- **확장성**: EDA는 비동기적 특성 덕분에 대량의 이벤트를 처리할 수 있으므로 다양한 요구사항을 충족하도록 애플리케이션을 확장하기에 이상적이다.
- **내결함성 향상**: EDA는 구성 요소 간의 독립성이 보장되므로 특정 구성 요소에 오류가 발생해도 전체 시스템이 중단될 가능성이 적다. 결과적으로 시스템 전반의 안전성이
  향상된다.

이 스타일에는 일반적으로 '중개자 _broker_'와 '중재자'라는 두 가지 구성 요소가 있다. 잘 알려진 EDA 구현으로는 발행/구독 _pub/sub_ 모델과 이벤트 스트리밍
모델이 있다.

- **발행/구독 모델**: 인프라가 구독을 추적하고 각 구독자 _subscriber_ 에게 이벤트를 전달한다. 이벤트가 한 번 수신되면 다시 받아볼 수 없으며 새 구독자는 과거
  이벤트를 볼 수 없다. 중개자는 발행자 _publisher_ 로부터 구독자에게로 전송되는 이벤트를 처리하고 전달하는 과정을 돕는다.
- **이벤트 스트리밍 모델**: 이벤트는 엄격한 순서와 내구성을 갖춘 로그에 기록된다. 클라이언트는 스트림의 어느 부분에서나 읽고 자신의 위치를 추적할 수 있어야 하므로,
  언제든지 참여해 이벤트를 다시 받아볼 수 있다.

이벤트 기반 아키텍처를 사용해 플러터 애플리케이션에 분석 지표를 구현함면 애플리케이션의 다른 부분에서 추적 로직을 효과적으로 분리할 수 있다. 다트의 기본 기능인 Stream과
StreamController를 사용해 (브로커나 이벤트 버스 _event bus_ 역할을 하는) 이벤트 관리 시스템을 만들 수 있다. 이를 어떻게 만드는지 살펴보자.

## 이벤트 클래스 정의하기

추적할 애널리틱스 이벤트에 관한 클래스를 만든다.

```dart
class PageViewEvent {
  String pageName;

  new(this.pageName);
}

class UserActionEvent {
  String actionName;
  Map<String, dynamic> parameters;

  new(this.actionName, this.parameters);
}
```

## 커스텀 이벤트 관리자 만들기

이벤트 전파 _broadcasting_ 를 관리할 StreamController를 사용해 커스텀 이벤트 관리자를 구현한다.

```dart
class EventManager {
  final _controller = StreamController.broadcast();

  void dispose() => _controller.close();

  void fire(dynamic event) => _controller.add(event);

  Stream get stream => _controller.stream;
}
```

## 애널리틱스 서비스 설정하기

이벤트 스트림을 수신하고 처리하는 애널리틱스 서비스를 만든다.

```dart
class AnalyticsService {
  final FirebaseAnalytics _analytics = FirebaseAnalytics();

  void listenToEvents(Stream eventStream) =>
      eventStream.listen((event) {
        if (event is PageViewEvent) {
          _analytics.setCurrentScreen(screenName: event.pageName);
        } else if (event is UserActionEvent) {
          _analytics.logEvent(name: event.actionName, parameters: event.parameters);
        }
      });
}

```

## 이벤트 초기화 및 수신

기본 애플리케이션 파일이나 함수에서 AnalyticsService를 초기화하고 이벤트를 수신한다.

```dart
// eventManager는 전역 변수
final eventManager = EventManager();

void main() {
  final analyticsService = AnalyticsService();
  analyticsService.listenToEvents(eventManager.stream);
  runApp(const MyApp());
}
```

## 이벤트 게시

이제 eventManager를 사용해 애플리케이션의 어디에서나 이벤트를 게시할 수 있다.

```dart
eventManager.fire(
  UserActionEvent(
    'AppStarted',
    {'appVersion': '1.0.0'}
  ),
);
```

이 접근 방식은 플러터 애플리케이션에서 이벤트를 처리하는 커스텀 솔루션을 제공하여 애널리틱스 추적 기능을 애플리케이션의 다른 부분과 독립적으로 구현할 수 있게 한다. 이 구현을 더
확장하자면 Navigator 1이나 2를 사용할 때 NavigatorObserver를 활용해 자체 observer를 만들고 실행할 수 있다. 아래 코드는 그 예시이다.

```dart
class AnalyticsNavigatorObserver extends NavigatorObserver {
  @override
  void didPush(Route<dynamic> route, Route<dynamic> previousRoute) {
    super.didPush(route, previousRoute);
    eventManager.fire(PageViewEvent(route.settings.name ?? 'unknown'));
  }
}
```

그러면 다음처럼 MaterialApp에서 사용할 수 있다.

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Analytics',
      home: MyHomePage(title: 'Analytics'),

      // <--- --->
      navigatorObserver: [AnalyticsNavigatorObserver(),],
    );
  }
}
```

또는 구성 요소의 어느 곳에서나 직접 이벤트를 발생시킬 수도 있다.

```dart
class ExamplePage extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Analytics')),
      body: Center(
        child: Column(
          mainAxisAlignment: .center,
          children: [
            ElevatedButton(
              onPressed: () {
                eventManager.fire(
                  // <--
                  UserActionEvent(
                    'ButtonClicked',
                    {'buttonId': 'startButton'}
                  ),
                );
              },
              child: const Text('start'),
            ),
          ],
        ),
      ),
    );
  }
}
```

다트의 Stream과 StreamController는 이벤트 시스템을 완전히 제어하게 해 주므로 특정 요구사항에 맞게 유연하게 구현할 수 있다.