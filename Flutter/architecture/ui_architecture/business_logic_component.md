# BLoC

**BLoC** _Business Logic Component_ 패턴은 플러터에서 상태를 관리하고 비즈니스 로직을 UI와 분리하는 아키텍처 모델이다. 이 패턴은 구글 팀에서
개발했으며 반응적이고 유지보수 가능한 애플리케이션을 만드는 데 도움을 준다. 여기서 중요한 점은 flutter_bloc 패키지와 BLoC 패턴은 다른 개념이라는 것이다. 여기서는
BLoC 패턴 자체이며 flutter_bloc 패키지는 BLoC 패턴을 더 쉽게 구현하게 도와주는 도구이다.

BLoC의 핵심 개념

- **관심사 분리**: BLoC는 비즈니스 로직을 UI 컴포넌트와 명확하게 분리해 UI와 비즈니스 로직이 긴밀하게 결합하지 않도록 한다. 이러한 분리는 코드의 가독성과 관리
  용이성을 높여준다.
- **반응성 및 스트림 기반**: BLoC는 다트의 스트림 기능을 사용해 애플리케이션 내에서 데이터 흐름을 처리한다. 이 접근 방식은 플러터의 반응형 특성과 잘 맞으므로 상태
  변화에 따라 UI가 효율적으로 업데이트 되도록 한다.
- **상태 관리**: BLoC는 상태를 체계적으로 관리하는 방법을 제공해 큰 규모의 복잡한 애플리케이션에서 상태 변화를 추적하고 디버그하며 유지보수하는 데 용이하다.
- **확장성**: 애플리케이션이 커지더라도 BLoC는 모듈화되고 재사용 가능한 구성 요소 덕분에 잘 확장할 수 있어 대규모 애플리케이션에 적합하다.

BLoC 패턴은 이벤트 기반 아키텍처와 계층형 아키텍처 스타일에서 영감을 얻었으며 3계층 아키텍처 패턴과 유사한 점이 있다. BLoC의 주요 구성 요소는 프레젠테이션 계층에 있으며
여기서 위젯들이 이벤트를 발산하고 상태 변화를 수신하기 위해 BLoC스트림을 구독한다.

3계층 아키텍처 패턴에서 구현했던 TODO 애플리케이션을 BLoC 아키텍처 패턴에 맞게 수정해보며 설명해보겠다.

## 데이터 계층

이 계층은 이전 구현과 대부분 동일하게 유지되며 LocalTodoDataSource와 RemoteTodoDataSource가 데이터 관련 작업을 처리한다.

```dart
// 로컬과 원격 데이터 소스들
class LocalTodoDataSource implements TodoRepository {}

class RemoteTodoDataSource implements TodoRepository {}
// 데이터 모델
class TodoDataModel {}
// 저장소 구현
class _TodoRepositoryImpl implements TodoRepository {}
```

## 도메인 계층

Todo 도메인 모델과 유스 케이스를 보존한다.

```dart
// 비즈니스 로직이 포함된 도메인 모델
class Todo extends TodoDataModel {}
// 유스 케이스 구현
class _TodoUseCases implements TodoUseCases {}
```

## 프레젠테이션 계층

BLoC 계층이 기존의 상태 관리 구현을 대체하게 된다.

사용자 상호작용이나 생명주기 이벤트를 나타내는 이벤트를 정의한다.

```dart
abstract class TodoEvent {}

class LoadTodos extends TodoEvent {}

class AddTodo extends TodoEvent {
  final Todo todo;

  new(this.todo);
}

class UpdateTodo extends TodoEvent {
  final Todo todo;

  new(this.todo);
}

class DeleteTodo extends TodoEvent {
  final String id;

  new(this.id);
}
```

UI의 다양한 상태를 나타내는 상태들을 정의한다.

```dart
abstract class TodoState {}

class TodosLoading extends TodoState {}

class TodosLoaded extends TodoState {
  final List<Todo> todos;

  new(this.todos);
}

class TodoError extends TodoState {}
```

이벤트를 처리하고 상태를 내보내는 Bloc을 구현한다. 이는 ChangeNotifier를 대체하는 역할을 한다.

```dart
class TodoBloc extends Bloc<TodoEvent, TodoState> {
  final TodoUseCases todoUseCases;

  new(this.todoUseCases) : super(TodosLoading()) {
    // 발생할 이벤트 수신체
    on<LoadTodos>(_onLoadTodos);
    // 그 외 이벤트 핸들러..
  }

  // 발생한 이벤트들을 처리
  Future<void> _onLoadTodos(LoadTodos event, Emitter<TodoState> emit) async {
    try {
      // 비즈니스 계층 유스 케이스 접근
      final todos = await todoUseCases.getTodos();
      // 새 상태를 전달해 모든 구독체에게 UI를 업데이트하도록 알림
      emit(TodoLoaded(todos));
    } catch (_) {
      emit(TodoError());
    }
  }
}

// 일반적으로 싱글톤 객체이거나 의존성 주입 프레임워크를 사용함
final todoBlocInstance = TodoBloc(todoUseCasesInstance);
```

프레젠테이션 계층에서 Bloc의 상태에 따라 UI를 빌드하는 데 BlocBuilder, BlocListener, BlocConsumer를 사용한다.

```dart
class TodoListScreen extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
          title: const Text('Todo List')
      ),
      // TodoBloc의 변경된 상태 수신
      body: BlocBuilder<TodoBloc, TodoState>( // <--
          builder: (context, state) {
            if (state is TodosLoading) {

            } else if (state is TodosLoaded) { // <--
              return ListView(
                  children: state.todos.map((element) => Text(element.title)).toList()
              );
            } else {
              return Column(
                children: [
                  const Text('Something went wrong'),
                  ElevatedButton(
                    onPressed: () {
                      // 필요에 따라 이벤트 추가
                      BlocProvider.of<TodoBloc>(context).add(
                        LoadTodos(),
                      )
                      ,
                    },
                    child: const Text('Retry'),
                  ),
                ],
              );
            }
          }
      ),
    );
  }
}
```

메인 함수에서 TodoBloc을 초기화하고 제공한다.

```dart
void main() {
  runApp(MaterialApp(
    // TodoListScreen에 필요한 BLoC 제공
    home: BlocProvider(
      // 즉시 LoadTodos 이벤트를 추가해 데이터 가져오기
      create: (context) =>
      todoBlocInstance
        ..add(
          LoadTodos(),
        ),
      child: const TodoListScreen(),
    ),
  ));
}
```

이 설정에서 TodoBloc은 UI에서 발생하는 이벤트를 수신하고 유스 케이스와 상호작용하며 UI가 수신하여 이에 따라 업데이트할 수 있는 상태를 내보낸다. 이 아키텍처 패턴은
스트림을 다뤄 반응형 프로그래밍 형태로 쉽게 만들어준다.

이 예시는 다른 계층은 변경하지 않고 프레젠테이션 계층을 어떻게 리팩터링하는지 보여준다. 다른 상태 관리에서도 동일한 작업을 수행할 수 있다.

애플리케이션에 따라 계층과 그 구성 요소가 변경될 수 있다. 예를 들어 많은 애플리케이션에서 프레젠테이션 계층은 UI와 BLoC으로 구성되며 BLoC 자체에 모든 비즈니스 로직이
포함된다. 도메인 계층은 오직 저장소만 포함하고 데이터 계층은 데이터 소스만 포함할 때가 많다.