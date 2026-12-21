# 엘리먼트 트리

위젯은 트리에서 자신의 위치 정보를 유지하지 않으므로 이를 제공하는 다른 메커니즘이 있다.
엘리먼트는 위젯의 부모, 자식, 크기, 렌더오브젝트 등에 관한 정보를 유지한다.

Widget 클래스 소스 코드만 봐도 이를 알 수 있다.

```dart
@immutable
abstract class Widget extends DiagnosticableTree {
  // ...
  @protected
  @factory
  Element createElement();
// ...
}
```

위젯을 생성할 때 플러터는 `createElement()` 메서드를 호출해 Element 타입의 객체를 반환하고
Element 클래스는 BuildContext를 구현한다는 점을 알 수 있다.

```dart
abstract class Element extends DiagnosticableTree implements BuildContext {}
```

BuildContext는 위젯의 `build()`메서드의 매개변수이다.
따라서 위젯은 빌드 메서드의 매개변수로 엘리먼트를 가져와 UI 트리에서 자신의 위치를 알 수 있다.

```dart
class CustomWidget extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return const SizedBox();
  }
}
```

엘리먼트 트리는 위젯 트리의 지속성을 유지하는 역할을 한다.
엘리먼트는 트리의 특정 위치에 있는 위젯을 나타낸다.
위젯과 그 기본 렌더링 객체의 생명주기를 관리하는 역할을 한다.
위젯과 달리 엘리먼트는 수명이 길고 변경도 가능하다.
엘리먼트는 위젯이 변경될 때 업데이트를 지속해서 관리한다.

플러터의 위젯 구조를 자세히 살펴보면 다양한 위젯이 구성되는 방식, 특히 그 엘리먼트를 살펴볼 때 흥미로운 차이를 발견할 수 있다.
예를 들어 StatelessWidget과 StatefulWidget은 ComponentElement에서 확장된다.

```dart
// packages/flutter/lib/src/widgets/framework.dart
abstract class StatelessWidget extends Widget {
  @override
  StatelessElement createElement() => StatelessElement(this);
}

class StatelessElement extends ComponentElement {}
```

이 코드로 생성되는 엘리먼트는 ComponentElement의 확장 객체인 StatelessElement다.
그러나 다른 플러터 프레임워크 위젯을 보면 상황이 달라진다.
예를 들어 SingleChildRenderObjectWidget을 확장하는 SizedBox는 궁극적으로 종류가 다른 엘리먼트인 RenderObjectElement를 상속받는다.

```dart
// packages/flutter/lib/src/widgets/basic.dart
class SizedBox extends SingleChildRenderObkjectWidget {}

// packages/flutter/lib/src/widgets/framework.dart
abstract class SingleChildRenderObjectWidget extends RenderObjectWidget {
  @override
  createElement() => SingleChildRenderObjectElement(thid);
}

// packages/flutter/lib/src/widgets/framework.dart
class SingleChildRenderObjectElement extends RenderObjectElement {}
```

ComponentElement는 다른 엘리먼트의 호스트 역할을 하며 하위 트리의 루트를 구성한다.
주목할 만한 점은 연관된 Render가 없다는 것이다.
ComponentElement는 RenderObject를 직접 생성하지 않고 다른 엘리먼트를 생성해 RenderObject를 간접적으로 생성한다.
반면에 엘리먼트 트리의 RenderObjectElement 노드는 렌더링의 레이아웃과 페인팅 단계에 적극적으로 관여한다.
이러한 엘리먼트는 렌더 트리의 해당 RenderObject 노드에 연결된다.
RenderObject는 크기 조정, 위치 지정, 히트 테스트 (적중 테스트, hit-testing), 페인팅과 같은 더 집중적인 작업을 수행해 UI 렌더링 작업의 대부분을
처리한다.
