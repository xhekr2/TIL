# MVVM

모델-뷰-뷰 모델 _model-view-view (MVVM) 패턴은 객체를 세 가지 구분된 그룹으로 분리하는 구조적 디자인 패턴이다.

- **모델**: 애플리케이션의 데이터와 비즈니스 로직을 나타낸다. 데이터 가져오기, 저장, 조작을 책임지며 백엔드 시스템이나 데이터베이스와 자주 통신한다.
- **뷰**: UI 컴포넌트에 해당한다. 뷰 모델 _view model_ 에서 제공하는 데이터를 표시하고 사용자 상호작용을 뷰 모델에 다시 전달한다. 플러터에서는 위젯이 뷰의
  역할을 한다.
- **뷰 모델**: 모델과 뷰 사이의 다리 역할을 한다. 뷰 대부분의 표시 로직을 처리하며 모델의 데이터를 뷰에 표시할 수 있는 값으로 변환한다.

MVVM 패턴을 사용하면 다음과 같은 여러 가지 이점이 있다.

- **관심사 분리**: MVVM은 비즈니스 로직과 UI 코드를 분리하여 코드의 조직을 개선한다. 이 분리는 개발 과정을 단순화하고 코드의 가독성을 높인다.
- **데이터 흐름**: 뷰는 뷰 모델과 상호작용해 정보를 표시하고 사용자 입력을 캡처한다. 뷰 모델은 모델과 통신해 데이터를 가져오거나 업데이트한다. 모델의 변화는 뷰 모델에
  전달되며 뷰 모델은 이에 따라 뷰를 업데이트한다.
- **반응성**: 플러터의 반응성은 MVVM과 시너지를 발휘한다. 뷰 모델은 모델의 변화에 자동으로 뷰를 업데이트할 수 있다.
- **상태 관리**: MVVM은 효율적인 상태 관리를 지원하므로 애플리케이션 상태의 변경 사항을 추적하고 관리하기 쉬워진다.

3계층, BLoC 패턴에서 구현했던 TODO 애플리케이션을 MVVM 아키텍처 패턴에 맞게 수정해보며 설명해보겠다.

## 모델

모델은 Todo 클래스, DataSource 인터페이스 및 그 구현체로 구성된다.

```dart
abstract class DataSource {
  Future<List<Todo>> fetchTodos();

  Future<void> addTodo(Todo todo);

  Future<void> updateTodo(Todo todo);

  Future<void> deleteTodo(String id);
}

class Todo {
  final String id, title;
  final String? createdAt, updatedAt;
  final bool isCompleted;

  new({
    required this.id,
    required this.title,
    this.createdAt,
    this.updatedAt,
    this.isCompleted = false
  });

  String get slug => title.toLowerCase().replaceAll(' ', '-');

  Map toJson() =>
      {
        'id': id,
        'title': title,
        'isCompleted': isCompleted,
        'createdAt': createdAt,
        'updatedAt': updatedAt,
      }

  factory Todo.fromJson(Map<String, dynamic> json) =>
      Todo(
        id: json['id'],
        title: json['title'],
        isCompleted: json['isCompleted'],
        createdAt: json['createdAt'],
        updatedAt: json['updatedAt'],
      );
}
```

그 외 다양한 데이터 소스를 구현한다.

```dart
class LocalTodoDataSource implements DataSource {
  @override
  Future<void> addTodo(Todo todo) => throw UnimplementedError();

  @override
  Future<void> updateTodo(Todo todo) => throw UnimplementedError();

  @override
  Future<void> deleteTodo(String id) => throw UnimplementedError();

  @override
  Future<List<Todo>> fetchTodos() {
    return Future.delayed(const Duration(milliseconds: 5000), () =>
    List<Todo>.generate(10, (i) =>
        Todo(
          id: '$i',
          title: 'Todo $i',
          isCompleted: false,
          createdAt: DateTime.now().toLocal().toIso8601String(),
          updatedAt: DateTime.now().toLocal().toIso8601String(),
        ),
    ));
  }
}

// 원격 데이터 소스
class RemoteTodoDataSource implements DataSource {}
```

## 뷰 모델

뷰 모델 클래스는 명령을 수신하고 모델을 업데이트하며 데이터를 수신한 후 UI를 업데이트하기 위해 뷰에 알린다.

```dart
class TOdoViewModel {
  final RemoteTodoDataSource _remoteDataSource;
  final LocalTodoDataSource _localDataSource;

  // notifier 가져오기 명령
  late final Command fetchTodosCommand;

  new(this._remoteDataSource, this._localDataSource) {
    // 할 일 가져오기 명령 생성 및 초기화
    fetchTodosCommand = Command(_fetchTodos);
  }

  List<Todo> _todos = [];

  List<Todo> get todos => _todos;

  // 실제 데이터 소스와 연결하기 위한 할 일 연결 구현
  Future<void> _fetchTodos() async {
    _todos = [];
    try {
      _todos = await _remoteDataSource.fetchTodos();
    } catch (_) {
      _todos = await _localDataSource.fetchTodos();
    }
  }
// 추가로 필요한 명령 메서드 구현
}

// 일반적을 싱글톤이거나 의존성 주입 프레임워크를 사용함
final TodoViewModel todoViewModelInstance = TodoViewModel(
  RemoteTodoDataSource(),
  LocalTodoDataSource(),
);
```

이 명령은 변경에 대한 알림이다. 실행 시 모델을 갱신하고 완료 시 UI에 변경 알림을 보낸다.

```dart
typedef CommandAction = Future<void> Function();

class Command extends ChangeNotifier {
  final CommandAction _action;
  bool _isExecuting = false;

  new(this._action);

  bool get isExecuting => _isExecuting;

  Future<void> execute() async {
    if (_isExecuting) return;
    _isExecuting = true;
    notifyListeners();
    try {
      await _action();
    } finally {
      _isExecuting = false;
      // 실행이 완료되면 리스너들에게 알림
      notifyListeners();
    }
  }
}
```

## 뷰

TodoList는 뷰 모델에 의존한다. ListenableBuilder를 사용해 데이터 바인딩을 수행하고 상호작용 시 뷰 모델의 기존 명령을 실행해 UI를 적절하게 업데이트한다.

```dart
class TodoListScreen extends StatelessWidget {
  final TodoViewModel todoViewModel;

  new({super.key, required this.todoViewModel}) {
    todoViewModel.fetchTodosCommand().execute(); // <--
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Todo List'),
      ),
      body: ListenableBuilder(
        // 가져오기 명령에 대한 알림 수신
          listenable: todoViewModel.fetchTodosCommand, // <--
          builder: (context, child) {
            return Column(
              children: [
                Expanded(
                  child: ListView.builder(
                      itemBuilder: (context, index) =>
                          Text(todoViewModel.todos[index].title),
                      itemCount: todoViewModel.todos.length
                  ),
                ),
                ElevatedButton(
                  onPressed: () {
                    // <--
                    if (!todoViewModel.fetchTodosCommand.isExecuting) {
                      // 할 일 가져오기 명령을 실행해 목록 업데이트
                      todoViewModel.fetchTodosCommand.execute();
                    }
                  },
                  child: Text(
                      todoViewModel // <--
                          .fetchTodosCommand
                          .isExecuting ? 'Loading..' : 'Refresh'
                  ),
                ),
              ],
            );
          }
      ),
    );
  }
}
```

이 패턴은 계층 아키텍처 스타이에도 잘 맞을 수 있다. 이 접근 방식에는 프레젠테이션 레이어가 오직 뷰와 뷰 모델로 구성되며 모델이 데이터 레이어가 된다.

다양한 MVVM 변형을 접할 수 있지만 이 구현 방식이 MVVM 패턴의 기본이다. 예를 들어 명령을 실행하는 대신 뷰 모델이 자신에게 메서드를 호출하고 변경에 대한 알림 역할을 할
수도 있다. 또는 모델이 다양한 소스에서 데이터를 집계하는 저장소를 가질 수도 있다. 얼마든지 이렇게 변형할 수 이쓰며 선택하는 방법은 애플리케이션의 규모와 특정 요구사항에 따라
달라질 수 있다.