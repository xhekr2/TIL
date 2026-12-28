# 아이솔레이트로 범위 확장하기

다트의 isolate는 독립적인 작업자로 스레드와 유사하지만 메모리를 공유하지 않으며 메인 애플리케이션 스레드와 병렬로 실행된다. 각 isolate에는 자체 메모리 영역
_heap_ 이 있으며 메모리 상태가 공유되지 않도록 보장해 더 예측 가능하고 안전한 코드를 작성하게 한다.

플러터 개발에서 최적의 성능과 원활한 사용자 경험을 달성하려면 특히 CPU 집약적인 작업을 효율적으로 관리해야 한다. 여기에 다트의 isolate 개념과 플러터의 compute
함수가 매우 유용하다.

먼저 동기 버전의 JSON 파싱 함수를 살펴보면 메인 스레드에서 실행되며 JSON 문자열이 크면 UI를 잠재적으로 차단할 수 있다.

```dart
Future<void> loadJsonDataSynchronously() async {
  setState(() => isLoading = true);

  final jsonString = await loadJsonString();
  final parsedJson = parseJson(jsonString); // <--

  setState(() {
    jsonData = parsedJson;
    isLoading = false;
  });
}
```

여기서는 parseJson 함수를 메인 스레드 내에서 직접 호출한다. parseJson 함수의 처리량이 많으면 파싱이 완료될 때까지 메인 스레드를 차단해 UI가 멈추거나 반응하지
않게 된다. 이제 compute를 사용해 JSON을 처리하도록 함수를 수정해보겠다.

```dart
Future<void> loadJsonDataAsynchronously() async {
  setState(() => isLoading = true);

  final jsonString = await loadJsonString();
  final parsedJson = await compute(
      parseJson,
      jsonString
  ); // <--

  setState(() {
    jsonData = parsedJson;
    isLoading = false;
  });
}
```

이 버전에서는 compute (parseJson, jsonString)이 새로운 Isolate를 생성하고, 초기 데이터 (jsonString)를 전달한 다음, 해당
Isolate에서 parseJson 함수를 실행한다.

플러터에서 compute 함수는 프레임워크가 동시성과 병렬 처리를 다루는 방식이다.

```dart
// packages/flutter/lib/src/foundation/isolate.dart
Future<R> compute<M, R>(ComputeCallback<M, R> callback, M message, {String? debugLabel}) {
  return isolates.compute<M, R>(callback, message, debugLabel: debugLabel);
}
```

이 함수는 isolate 네임스페이스 내에서 또 다른 compute 함수를 호출한다. 이 내부 compute 함수의 구현은 다음과 같다.

```dart
Future<R> compute<M, R>(isolates.ComputeCallback<M, R> callback,
    M message, {
      String? debugLabel,
    }) async {
  debugLabel ??= kReleaseMode ? 'compute' : callback.toString();

  return Isolate.run<R>(() {
    return callback(message);
  }, debugName: debugLabel);
}
```

이 코드를 살펴보면 isolate.compute의 핵심 작업이 Isolate.run을 호출하는 것임을 알 수 있다. Isolate.run 메서드를 사용하면 제공된 함수를 실행하는
새로운 Isolate를 생성하고 단일 메시지를 메인 Isolate로 보내면 즉시 종료된다. 이 메커니즘은 플러터에서 짧은 기간 실행되는 백그라운드 작업을 수행하는 데 매우
유용하다. 처리를 별도의 Isolate로 이동함으로써 UI 렌더링을 담당하는 메인 스레드가 방해받지 않고 반응성을 유지할 수 있다.

이러한 짧은 기간 동작하는 Isolate는 편리하고 구현하기 쉽지만 특정 성능 비용이 따른다. 새로운 Isolate를 생성하고 Isolate 간 객체를 전송하는 데는 손실이
발생한다. 특히 큰 객체를 다루거나 빈번하게 Isolate를 생성할 때 이런 부하가 눈에 띄게 되는데, 생성할 때마다 새로운 실행 컨텍스트와 메모리 할당이 필요하기 때문이다.

반면에 장기간 사랑있는 Isolate (백그라운드 작업자 _background worker_ 라고도 함)는 지속적인 실행이 필요하거나 시간이 지나면서 자주 통신해야 하는 작업에
사용한다. 이러한 Isolate는 애플리케이션의 생명주기 동안 지속되거나 반복되는 프로세스에 이상적이다. 예를 들어 이미지 처리와 같이 지속적으로 복잡한 계산이 필요한
애플리케이션에서는 장기간 동작하는 Isolate를 사용해 무거운 작업을 분산할 수 있다.

다트에서는 장기 실행 Isolate 간의 통신을 설정하는 데 두 가지 클래스 (ReceivePort와 SendPort)를 사용한다. 이 포트들은 Isolate 간의 상호작용을
가능하게 한다. SendPort는 StreamController처럼 작동하며 send () 메서드로 메시지를 보낸다. ReceivePort는 수신자 역할을 하며 새로운 메시지가
도착할 때 콜백을 호출한다.

다음은 IsolateController 클래스에 중점을 둔 간단한 설명이다. 먼저 Isolate에 정보를 전달할 데이터 모델을 정의한다. 여기서 ComputationModel은
계산 작업용 데이터를 보유한다.

```dart
class ComputationModel {
  final int iterations, factor;

  new(this.iterations, this.factor);
}
```

다음으로 ComputationModel의 데이터를 사용해 계산을 집중적으로 수행하는 computeSum 함수를 만든다.

```dart
int computeSum(ComputationModel model) {
  int sum = 0;
  for (int i = 1; i <= model.iterations; i++) {
    sum += i * model.factor;
  }
  return sum;
}
```

Isolate 간의 통신을 설정하려면 새로운 Isolate에서 실행되는 workerTask라는 함수를 시작한다. 이 함수는 통신에 사용할 ReceivePort를 설정하고
SendPort를 메인 Isolate로 다시 보낸다.

```dart
void workerTask(SendPort mainSendPort) async {
  // 1. 메인 스레드에서 보내는 초기 메시지는 mainSendPort
  ReceivePort workerReceivePort = ReceivePort();
  //2. 메인 스레드로 작업자의 sendPort를 보냄
  mainSendPort.send(workerReceivePort.sendPort);
  // 3.모든 메시지를 확인하고 필요한 것에 응답함
  await for (final message in workerReceivePort) {
    if (message is ComputationModel) {
      // 4. 계산 결과를 메신 스레드로 보냄
      mainSendPort.send(computeSum(message))
    }
  }
}
```

메인 스레드에서 ReceivePort를 생성하고 workerTask와 ReceivePort의 sendPort를 인수로 전달해 Isolate를 생성한다.

```dart
void main() async {
  ReceivePort mainReceivePort = ReceivePort();
  final isolate = await Isolate.spawn(
    workerTask,
    mainReceivePort.sendPort, // 초기 메시지
  );
}
```

이 설정에서는 Isolate.spawn에 두 가지 주요 인수가 필요하다. 할당된 작업을 처리할 함수와 초기 메시지다. 초기 메시지로 메인 스레드의 sendPort를 전달하며 이는
workerTask의 인수로도 사용된다.

작업자 isolate와 통신 링크를 설정하는 데 Completer를 사용한다. 작업자의 sendPort를 받아올 수 있으므로 메인 isolate에서 통신이 가능해진다. 메인 수신
포트로 듣고 있으며 작업자가 처음 보낸 SendPort를 받으면 작업자의 sendPort와 성공적으로 연결되었음을 알리고 메싲 교환을 시작할 수 있다.

```dart
void main() async {
  ReceivePort mainReceivePort = ReceivePort();

  final isolate = await Isolate.spawn(workerTask, mainReceivePort.sendPort);
  final completer = Completer<SendPort>();

  mainReceivePort.listen((message) {
    if (message is SendPort) completer.complete(message);
    if (message is int) print(message);
  },);

  SendPort workerSendPort = await completer.future;
  workerSendPort.send(ComputationModel(10000, 5));

  await Future<void>.delayed(const Duration(milliseconds: 4000));

  mainReceivePort.close();
  isolate.kill(priority: Isolate.immediate);
}
```

다음을 순차적으로 진행한다.

1. 메인 isolate가 ReceivePort를 생성하고 그 sendPort를 하위 isolate로 전달한다.
2. 하위 isolate는 자신의 sendPort를 메인 isolate로 다시 보낸다.
3. 메인 isolate는 메시지와 sendPort를 보내 응답을 받는다.
4. 하위 isolate는 이 메시지를 받아 필요한 작업을 수행한 후 결가를 기본 isolate로 전송한다.

또한 isolate를 직접 관리하려면 세 가지 필수 함수를 이해해야 한다.

- **Isolate.kill ()**: isolate가 작업을 완료하기 전에 강제로 종료시킨다.
- **Isolate.pause ()**: isolate의 실행을 일시적으로 중단한다.
- **Isolate.resume ()**: 일시 중단된 isolate의 작업을 재개한다.

Isolate.kill ()을 사용하는 예제다.

```dart
void main() async {
  ReceivePort mainReceivePort = ReceivePort();
  ReceivePort onExitPort = ReceivePort();

  final isolate = await Isolate.spawn(
    workerTask,
    mainReceivePort.sendPort,
    onExit: onExitPort.sendPort,
  );
  // ...
  onExitPort.listen((message) => exit(0),);
  // ...
  isolate.kill(priority: Isolate.immediate);
}
```

isolate가 종료되고 작업을 마치면 프로그램을 종료할 수 있다.

isolate를 이해하면 간단하게 만들 수 있지만 확장성에 있어서는 더 나은 접근 방식이 있을 수 있다. isolate는 StreamController와 유사하게 동작할 수
있으므로 isolate를 컨트롤러나 서비스 내에 캡슐화하면 더 다양하고 재사용 가능하며, 다양한 응용 프로그램에 사용자 친화적으로 만들 수 있다.

```dart
import 'dart:io';
import 'dart:isolate';

typedef WorkerHandler<O, P> = O Function(P);

class CreateWorker<O, P> {
  final WorkerHandler<O, P> handler;
  final SendPort sp;

  new(this.handler, this.sp);

  void call(SendPort _) {
    final rp = ReceivePort();
    sp.send(rp.sendPort);
    rp
        .takeWhile((element) => element is P)
        .cast<P>()
        .map(handler)
        .listen(sp.send);
  }
}

class IsolateController<O, P> {
  final ReceivePort mainReceiverPort, onExitRp, onErrorRp;
  final SendPort mainSendPort, communicatorSendPort;
  final Isolate isolate;
  final Stream<dynamic> broadcastRp;

  late Capability? _resumeCap;

  IsolateController._({
    required this.mainReceiverPort,
    required this.onExitRp,
    required this.onErrorRp,
    required this.mainSendPort,
    required this.communicatorSendPort,
    required this.isolate,
    required this.broadcastRp,
  });

  static Future<IsolateController<O, P>> create<O, P>(WorkerHandler<O, P> handler,) async {
    final mainReceiverPort = ReceivePort();
    final onExitRp = ReceivePort();
    final onErrorRp = ReceivePort();
    final mainRpSendPort = mainReceiverPort.sendPort;
    final communicator = CreateWorker(handler, mainRpSendPort);

    final isolate = await Isolate.spawn(
      communicator,
      mainRpSendPort,
      debugName: 'IsolateController',
      onExit: onExitRp.sendPort,
      onError: onErrorRp.sendPort,
    );

    final broadcastRp = mainReceiverPort.asBroadcastStream();
    final SendPort communicatorSendPort = await broadcastRp.first;

    return IsolateController._(
      mainReceiverPort: mainReceiverPort,
      onExitRp: onExitRp,
      onErrorRp: onErrorRp,
      mainSendPort: mainRpSendPort,
      communicatorSendPort: communicatorSendPort,
      isolate: isolate,
      broadcastRp: broadcastRp,
    );
  }

  void add(P payload) => communicatorSendPort.send(payload);

  void dispose() {
    mainReceiverPort.close();
    isolate.kill(priority: Isolate.immediate);
  }

  void pause() {
    _resumeCap = isolate.pause(isolate.pauseCapability);
  }

  void resume() {
    if (_resumeCap == null) return;
    isolate.resume(_resumeCap!);
    ping();
  }

  void ping() {
    final onPongMessage = ReceivePort();
    isolate.ping(
      onPongMessage.sendPort,
      response: 'pong',
      priority: Isolate.immediate,
    );
    onPongMessage
        .takeWhile((element) => element is String && element == 'pong')
        .take(1)
        .cast<String>()
        .first
        .then(stdout.writeln);
  }

  Stream get onExit => onExitRp.asBroadcastStream();

  Stream get onError => onErrorRp.asBroadcastStream();

  Stream<P> get onData =>
      broadcastRp.takeWhile((element) => element is P).cast<P>();
}
```

다트 isolate를 처리하는 구조화된 접근 방식을 따르는 이 코드를 분할해서 설명해보겠다.

## WorkerHandler의 정의

```dart
typedef WorkerHandler<O, P> = O Function(P);
```

P 타입의 입력을 받아 O 타입의 결과를 반환하는 제네릭 _generic_ 함수 타입인 WorkerHandler를 정의한다.

## createWorker 클래스 정의

```dart
class CreateWorker<O, P> {
  final WorkerHandler<O, P> handler;
  final SendPort sp;

  new(this.handler, this.sp);

  void call(SendPort _) {
    final rp = ReceivePort();
    sp.send(rp.sendPort);
    rp
        .takeWhile((element) => element is P)
        .cast<P>()
        .map(handler)
        .listen(sp.send);
  }
}
```

이 클래스는 isolate를 위한 작업자의 업무를 생성하도록 설계되었다. **handler**는 P 타입의 메시지를 처리하고 O 타입의 결과를 반환하는 함수다. sp는 메인
isolate로 결과를 전달하는 SendPort다. call 메서드는 들어오는 메시지에 사용할 ReceivePort (rp)를 설정하고, 해당 SendPort를
메인 isolate로 보내며, 들어오는 메시지를 듣는다. handler는 각 P 타입의 메시지를 처리하고 결과는 sp를 통해 다시 보낸다.

## IsolateController 클래스

### 클래스 속성

다양한 ReceivePort와 SendPort를 관리해 통신을 담당한다. 생성된 Isolate에 대한 참조를 유지한다. **broadcastRp**는 메인 수신 포트로부터 메시지를
브로드캐스트하는 스트림이다. **communicatorSendPort**는 worker에 메시지를 보내는 SendPort다.

### 필요 메서드 생성

```dart
static Future<IsolateController<O, P>> create<O, P>(
  WorkerHandler<O, P> handler,
) async {
  final mainReceiverPort = ReceivePort();
  final onExitRp = ReceivePort();
  final onErrorRp = ReceivePort();
  final mainRpSendPort = mainReceiverPort.sendPort;
  final communicator = CreateWorker(handler, mainRpSendPort);
  
  final isolate = await Isolate.spawn(
    communicator,
    mainRpSendPort,
    debugName: 'IsolateController',
    onExit: onExitRp.sendPort,
    onError: onErrorRp.sendPort,
  );
  
  final broadcastRp = mainReceiverPort.asBroadcastStream();
  final SendPort communicatorSendPort = await broadcastRp.first;
  
  return IsolateController._(
    mainReceiverPort: mainReceiverPort,
    onExitRp: onExitRp,
    onErrorRp: onErrorRp,
    mainSendPort: mainRpSendPort,
    communicatorSendPort: communicatorSendPort,
    isolate: isolate,
    broadcastRp: broadcastRp,
  );
}
```

이 메서드는 IsolateController 인스턴스를 초기화한다. CreateWorker를 진입점으로 해 새로운 isolate를 생성하고 handler를 전달한다. 종료 및 오류
모니터링에 사용할 ReceivePort를 설정하고 isolate와의 통신에 사용할 SendPort를 가져온다.

### 기타 구현 메서드

- **add**: 작업자 isolate에 페이로드를 보내 처리한다.
- **dispose**: isolate를 종료하고 통신 포트를 닫는다.
- **pause, resume**: isolate의 실행을 제어한다.
- **ping**: isolate에 핑 메시지를 보내고 응답 'pong'을 기다린다. 이는 isolate가 응답하고 살아 있는지 확인하는 데 유용하다.
- **onExit, onError, onData**: 종료 이벤트, 오류, 작업자 isolate로부터 데이터를 수신하는 스트림을 모니터링한다.

이 설정은 메인 isolate와 작업자 isolate 간의 효율적이고 제어된 통신을 가능하게 한다. 이는 isolate를 생성하고 관리하는 복잡성을 캡슐화해 작업자에게 작업을
보내고 응답을 처리하는 더 간단한 인터페이스를 제공한다.

IsolateController는 서로 다른 입력 및 출력 클래스와 다양한 객체로 인스턴스화할 수 있으며 데이터를 수신하는 여러 수신자를 가질 수 있다. 이를 통해 집약적인 작업을
백그라운드 작업자에게 위임해 플러터나 다트 애플리케이션의 성능과 반응성을 향상할 수 있다. 여기서 핵심은 애플리케이션의 생명주기를 모니터링하고 필요하지 않은 작업자를 적절히
일시중지, 재개, 폐기함으로써 자원을 효율적으로 관리하는 것이다.

isolate는 애플리케이션의 메인 스레드의 응답성을 유지하기 위해 CPU 집약적인 작업에 사용하는 것이 가장 적합하다.

이 클래스를 사용하는 방법은 다음과 같다.
```dart
// 무거운 연산이라고 가정
int sum(int end) {
  int sum = 0;
  for (int i = 0; i < end; i++) {
    sum += i * 5;
  }
  return sum;
}

void main() async {
  final isolateController = await IsolateController.create<int, int>(sum);
  isolateController
    ..add(1000)..add(200)..add(500)
    ..ping()
    ..onData.listen(print)
    ..onError.listen((element) {
      print(element);
      exit(1);
    })
    ..onExit.listen((element) {
      print(element);
      exit(0);
    });
  Future<void>.delayed(
    const Duration(milliseconds: 2000),
        () => isolateController.pause(),
  );
  Future<void>.delayed(
    const Duration(milliseconds: 3000),
        () => isolateController.ping(),
  );
  Future<void>.delayed(
    const Duration(milliseconds: 4000),
        () => isolateController.resume(),
  );
  Future<void>.delayed(
    const Duration(milliseconds: 5000),
        () => isolateController.ping(),
  );
  Future<void>.delayed(
    const Duration(milliseconds: 6000),
        () => isolateController.add(100),
  );
  Future<void>.delayed(
    const Duration(milliseconds: 7000),
        () => isolateController.dispose(),
  );
}

// console log

// pong -> 처음 ping 실행
// 2502500 -> 처음 add 함수 실행
// 100500 -> 두 번째 add 함수 실행
// 626250 -> 세 번째 add 함수 실행
// pong -> 3초 이후 ping 실행
// pong -> resume 이후 ping 실행
// pong -> 5초 이후 ping 실행
// 25250 -> 6초 후 add 함수 실행
// null -> 7초 후 dispose 실행
```