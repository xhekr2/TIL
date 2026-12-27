# 비동기 프로그래밍

다트와 플러터에서 Future, async, await의 조합은 비동기 프로그래밍에 간소화된 접근 방식을 제공한다.

```dart
Future<String> fetchData() async {
  await Future.delayed(const Duration(milliseconds: 2000));
  return 'Data retrieved';
}

Future<void> main() async {
  String data = await fetchData();
  print(data);
}
```

async와 await 키워드는 함께 작동해 Future의 사용성을 높인다. 함수에 async를 표시하면 해당 함수는 비동기 함수로 변환되는 대신 Future를 반환한다. 이로써
함수는 길고 복잡한 작업을 수행하면서 이벤트 루프가 다른 이벤트를 계속 처리할 수 있게 하며 반응성 있는 애플리케이션을 유지하는 데 중요한 역할을 한다. await 키워드는
async 함수 내에서 사용하며 관련된 Future가 완료될 때까지 실행을 일시 중지해 동기 코드 흐름을 모방하면서 값을 효과적으로 추출한다.

플러터의 FutureBuilder 위젯은 Future와의 최신 상호작용 snapshot을 기반으로 자신을 빌드하도록 설계되었다. FutureBuilder는 Future와
builder 함수를 받는다. 이 builder 함수는 Future의 로딩, 성공, 오류 상태에 따라 UI를 구성하도록 설계되었다.

```dart
class MyApp extends StatelessWidget {
  const new({super.key});

  Future<String> fetchData() async {
    // 네트워크 요청 시뮬레이션
    await Future.delayed(const Duration(milliseconds: 2000));
    return 'Data loaded';
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(
          child: FutureBuilder(
            future: fetchData(),
            builder: (context, snapshot) {
              if (snapshot.connectionState == .waiting) {
                return const CircularProgressIndicator();
              } else if (snapshot.hasError) {
                return Text('error: ${snapshot.error}');
              } else {
                return Text('Fetched Data: ${snapshot.data}');
              }
            },
          ),
        ),
      ),
    );
  }
}
```

여기서 fetchData ()는 Future<String>을 반환하는 비동기 작업을 시뮬레이션한 것이다. FutureBuilder는 이 Future를 수신하고 builder 함수는
Future의 진행 상황에 따라 다른 UI 상태를 빌드한다. 대기 중에는 로딩 화면을 표시하고, 오류가 발생하면 오류 메시지를 표시하며 성공적으로 완료되면 실제 데이터를 표시한다.

## 비동기 데이터 흐름 관리하기

스트림은 비동기 이벤트의 연속이다. 이는 데이터를 전달하는 파이프로 수신자가 구독해 새로운 데이터가 스트림을 통해 전달될 때마다 반응할 수 있다.

플러터에서는 시간이 지나면서 변경되는 데이터에 반응하므로 업데이트가 필요한 위젯에 특히 유용하다.

**단일 구독 스트림 _single-subscription stream_** 은 라디오 방송과 같다. 여러 수신자가 있을 수 있지만 한번에 하나만 활성 상태일 수 있다. 수신자가
듣기를 멈추면 스트림이 일시 중지되며 나중에 재개할 수 있다.

```dart
void main() {
  final controller = StreamController<int>();

  final Stream<int> stream = controller.stream;

  final subscription = stream.listen(
        (event) => print('Received event: $event'),
    onDone: () => print('Stream is closed'),
    onError: (e) => print('error: $e'),
  );

  for (int i = 0; i < 3; i++)
    controller.sink.add(i);

  controller.close();
}
```

**브로드캐스트 스트림 _broadcast stream_** 은 여러 수신자를 허용하며 청취자가 있든 없든 이벤트를 게속 발생시킨다.

```dart
void main() {
  final controller = StreamController<int>.broadcast();

  final Stream<int> stream = controller.stream;

  stream.listen((event) => print('first subscriber received: $event'));
  stream.listen((event) => print('second subscriber received: $event'));

  for (int i = 0; i < 3; i++)
    controller.sink.add(i);

  controller.close();
}
```

플러터는 스트림을 활용해 사용자 인터페이스 이벤트와 기타 비동기 상호작용을 처리한다. 예를 들어 StreamBuilder 위젯은 스트림을 수신하고 받은 데이터에 따라 UI의 일부를
다시 빌드할 수 있다.