# 위젯 트리

위젯 트리는 플러터 개발자가 가장 직접적으로 상호작용하는 부분으로, UI의 구조와 속성을 정의하는 위젯의 계층 구조이다.
위젯은 불변이므로 매개변수나 상태가 변경될 때마다 새로운 값으로 다시 빌드된다.

```dart
Scaffold(
  appBar: AppBar(
    title: Text('Flutter trees'),
  ),
  body: Center(
    child: Padding(
      padding: const .all(8.0),
      child: Text('Exploring Flutter Trees'),
    ),
  ),
);
```

StatelessWidget이나 StatefulWidget 클래스로 더 많은 위젯을 만들 때 개발자는 암묵적으로 Widget 클래스에서 상속받는다.
위젯을 만들 때 StatelessWidget이나 StatefulWidget 클래스를 상속한 클래스를 만들어 사용하는데,
이 클래스들이 Widget 클래스를 상속하는 구조이기 때문이다.

```dart
// packages/flutter/lib/src/widgets/framework.dart
abstract class StatelessWidget extends Widget {}

abstract class StatefulWidget extends Widget {}
```

Widget 클래스도 불변이다.
따라서 Widget 클래스를 상속한 StatelessWidget이나 StatefulWidget 클래스도 불변이며 개발자가 만드는 위젯들도 불변이다.

```dart
@immutable
abstract class Widget extends DiagnosticableTree {}
```