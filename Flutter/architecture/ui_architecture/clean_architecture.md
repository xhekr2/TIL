# 클린 아키텍처

클린 아키텍처 _clean architecture_ 를 UI 패턴으로 논의하는 것은 적절하지 않다. 세부 구현 제안을 포함한 아키텍처의 청사진이기 때문이다. 그러나 이 개념은 UI
개발에 유익하다. 클린 아키텍처를 이해하려면 도메인 중심 아키텍처의 개념을 파악해야 한다.

## 도메인 중심 아키텍처

도메인 중심 아키텍처 _domain-centric architecture_ 는 소프트웨어 설계에서의 패러다임 전환을 나타낸다. 데이터 베이스 중심 _database-centric_
에서 도메인 중심으로 소프트웨어 아키텍처의 초점이 근본적으로 변화해야 함을 강조한다.

전통적인 3계층 데이터베이스 중심 아키텍처는 데이터베이스를 중심으로 UI, 비즈니스 로직, 데이터 접근 계층이 이를 둘러싸는 형태이다. 반면에 도메인 중심 아키텍처는 도메인 모델을
우선시하며 데이터베이스와 다른 외부 요소를 구현 세부 사항으로 취급한다.

도메인 중심 아키텍처의 주요 유형은 다음과 같다.

- **헥사고날 아키텍처** _hexagonal architecture_: 애플리케이션 계층이 중앙에 있고 포트와 어댑터가 이를 둘러싼 계층형 아키텍처다. 이러한 어댑터는
  아키텍처가 UI, 데이터베이스, 외부 시스템에 독립적으로 작동하게 하므로 고립된 테스트가 가능해진다.
- **어니언 아키텍처** _onion architecture_: 이 아키텍처도 도메인을 중심에 두고 그 주위를 애플리케이션 계층이 둘러싼다. 외부 계층에는 얇은 UI 계층과
  영속성을 위한 인프라 계층이 포함된다. 모든 의존성이 도메인 쪽으로 향해야 함을 강조한다.
- **클린 아키텍처**: 다른 두 가지와 유사하게 엔티티가 중심에 있고 애플리케이션 계층을 형성하는 유스 케이스가 있다. 외부 계층은 다양한 외부 의존성에 대한 포트와 어댑터로
  구성된다.

도메인 중심 아키텍처는 애플리케이션의 높은 복잡성과 긴 생명주기 때문에 현대 소프트웨어 개발에서 점점 더 중요해지고 있다. 이 접근 방식은 현대 개발 관행과 일치하며 확장성,
유지보수성, 적응성을 향상한다.

## 클린 아키텍처 계층

클린 아키텍처는 책임이 각기 다른 여러 계층으로 시스템을 나누기를 권장한다.

- **엔티티 계층**: 이 객체들은 애플리케이션의 전사적 정책과 비즈니스 규칙을 나타낸다.
- **유스 케이스 계층**: 비즈니스 로직을 포함하고 엔티티와 인터페이스 어댑터 간의 데이터 흐름을 조정한다.
- **인터페이스 어댑터 계층**: 컨트롤러, 게이트웨이, 프리젠터, 뷰를 포함하며 외부 계층에 필요한 데이터 형식과 유스 케이스 및 엔티티에 가장 적합한 형식 간의 데이터를
  변환한다.
- **프레임워크 및 드라이버 계층**: 데이터베이스, 웹, UI 프레임워크를 포함하며 비즈니스 로직이 아닌 구현 세부 사항에 초점을 맞춘다.

클린 아키텍처는 여러 원칙에 기반하며 그중 하나가 의존성 규칙이다. 이 규칙은 의존성이 하상 안쪽을 가리켜야 한다고 명시한다. 즉, 애플리케이션의 내부 계층은 외부 계층에
독립적이어야 한다. 예를 들어 비즈니스 규칙은 데이터베이스와 사용자 인터페이스를 비밀로 유지해야 한다. 이 규칙은 각 계층이 자신의 관심사에 책임을 지도록 해서 시스템을 쉽게
관리하고, 적응시키며, 테스트할 수 있게 한다.

## 플러터와 클린 아키텍처

클린 아키텍처는 최소 세 개의 계층으로 구성되며 요구사항에 따라 더 많은 계층이 추가될 수 있다.

- 프레젠테이션 계층은 사용자 인터페이스와 상태 홀더를 포함한다.
- 도메인 계층은 순수 비즈니스 로직을 구성하는 유스 케이스, 엔티티, 컨트렉트를 포함한다. UI와 데이터 계층은 모두 이 계층에 접그날 수 있다.
- 데이터 계층은 저장소, 데이터 소스, 모델, 매퍼를 포함한다. 데이터 계층의 주요 역할은 데이터 모델을 엔티티로 변환하거나 그 반대로 변환하는 것이다. 도메ㅣㄴ 계층은 데이터
  타입이나 변환 방법을 알지 못한다. 데이터 계층의 매퍼가 필요한 이유는 도메인 계층의 요구에 딸 데이터를 변환하기 때문이다.

이미 유사한 3계층 저장소 패턴을 구현했다. 주요 차이점은 데이터 계층과 프레젠테이션 계층이 도메인 계층에 접근하는 데 중점을 둔다는 것이다.

폴더 구조

```
lib/todo_clean_architecture/
  data/
    data.dart
    datasource/
      local_datasource.dart
      remote_datasource.dart
    models/
      todo_mapper.dart
      todo_model.dart
    repositories/
      todo_repository.dart
  domain/
    contracts/
      todo_data_contract.dart
    domain.dart
    entities/
      todo.dart
    usecases/
      delete_todo_usecase.dart
      get_todo_usecase.dart
      get_todos_usecase.dart
  main.dart
  presentation/
    presentation.dart
    presenters/
      state.dart
    widgets/
  ui.dart
```

가장 중요한 도메인 계층 구현부터 시작하겠다.

### 도메인 계층

다른 계층에 연결되지 않은 비즈니스 로직은 여기에 배치해야 한다.

필요한 로직이 있는 비즈니스 엔티티이다. 이 엔티티는 데이터 모델이 어떻게 구조화되거나 파생되는지 알지 못한다.

```dart
class Todo {
  final String id, title;
  final String? createdAt, updatedAt;
  final bool isCompleted;

  new({
    required this.id,
    required this.title,
    this.createdAt,
    this.updaedAt,
    this.isCompleted = false,
  });

  // 비즈니스 로직 예시
  get slug => title.toLowerCase().replaceAll(' ', '-');
}
```

유스 케이스는 애플리케이션별 비즈니스 규칙을 캡슐하하고 엔티티 (비즈니스 개체)와의 데이터 흐름을 관리하는 데 매우 중요하다. 사용 사례는 기본적으로 시스템 내에서 수행할수 있는
작업을 나타낸다.

```dart
class GetTodosUseCase {
  final TodoRepository todoRepository;

  new({required this.todoRepository});

  Future<List<Todo>> call() async => todoRepository.fetchTodos();
}
```

데이터 계층의 저장소가 구현해야 하는 인터페이스이다.

```dart
abstract interface class TodoRepository {
  Future<List<Todo>> fetchTodos();

  Future<void> addTodo(Todo todo);

  Future<void> updateTodo(Todo todo);

  Future<void> deleteTodo(String id);
}
```

### 데이터 계층

이 계층은 다양한 소스에서 데이터를 검색하고 데이터 모델 개체를 도메인 모델에 정의된 엔티티 개체에 매핑한다.

다양한 소스에서 다양하게 변형되어 수신된 데이터 모델이다.

```dart
class TodoModel {
  final String id, title;
  final String? createdAt, updatedAt;
  final bool isCompleted;

  new({
    required this.id,
    required this.title,
    this.createdAt,
    this.updaedAt,
    this.isCompleted = false,
  });

  Map toJson() {
    return {
      'id': id,
      'title': title,
      'isCompleted': isCompleted,
      'createdAt': createdAt,
      'updatedAt': updatedAt,
    };
  }

  factory TodoModel.fromJson(Map<String, dynamic> json) {
    return TodoModel(
        id: json['id'],
        title: json['title'],
        isCompleted: json['isCompleted'],
        createdAt: json['createdAt'],
        updatedAt: json['updatedAt']
    );
  }
}
```

데이터 계층과 도메인 계층 엔티티 간의 데이터 모델 변환을 담당한다.

```dart
class TodoMapper {
  static Todo fromEntity(TodoModel todoModel) {
    return Todo(
      id: todoModel.id,
      title: todoModel.title,
      isCompleted: todoModel.isCompleted,
      createdAt: todoModel.createdAt,
      updatedAt: todoModel.updatedAt,
    );
  }

  static TodoModel toEntity(Todo todo) {
    return TodoModel(
        id: todo.id,
        title: todo.title,
        isCompleted: todo.isCompleted,
        createdAt: todo.createdAt,
        updatedAt: todo.updatedAt
    );
  }

  static List<Todo> transformToModelList(List<TodoModel> models) {
    return models.map((e) => fromEntity(e)).toList();
  }
}
```

로컬 파일 관리, 데이터베이스, HTTP 호출 등 다양한 데이터 소스를 사용할 수 있다.

```dart
class LocalTodoDataSource {
  Future<List<Todo>> fetchTodos() {
    return Future.delayed(const Duration(milliseconds: 5000),
          () =>
      List<Todo>.generate(10,
            (i) =>
            TodoMapper.fromEntity(
              TodoModel(
                id: '$i',
                title: 'Todo $i',
                isCompleted: false,
                createdAt: DateTime.now().toLocal().toIso8601String(),
                updatedAt: DateTime.now().toLocal().toIso8601String(),
              ),
            ),
      ),
    );
  }
}
```

데이터 소스가 반드시 컨트렉트와 관계가 있을 필요는 없다. 하지만 로컬 데이터 소스와 원격 데이터 소스 간의 데이터 소스가 동일한 인터페이스를 구현하도록 인터페이스를 만드는 편이
좋다.

데이터 계층에 필요한 도메인 컨트렉트를 구현한다.

```dart
class TodoRepositoryImpl implements TodoRepository {
  final LocalTodoDataSource localDataSource;
  final RemoteTodoDataSource remoteDataSource;

  const new({
    required this.localDataSource,
    required this.remoteDataSource
  });

  @override
  Future<List<Todo>> fetchTodos() async {
    try {
      return remoteDataSource.fetchTodos();
    } catch (_) {
      return localDataSource.fetchTodos();
    }
  }

// 로컬 및 원격 데이터 원본을 결합하는 로직 구현
}
```

추상화 수준은 프로젝트의 규모와 조직에 따라 다르다. 조직의 규모가 클수록 추상화하고 컨트렉트를 맺는 일이 더 중욯다.

### 프레젠테이션 계층

이 계층은 현재 상태를 저장하고 사용자 인터페이스가 올바르게 표현되도록 업데이트한다.

상태, 표시자 호출, 뷰 모델은 상태를 관리하고 유스 케이스를 실행해 화면에 반영하는 역할을 한다.

```dart
class TodoState extends ChangeNotifier {
  GetTodosUseCase getTodosUseCase;

  new({
    required this.getTodosUseCase,
  });

  List<Todo> _todos = [];

  @override
  List<Todo> get todo => _todos;

  @override
  Future<void> getTodos() async {
    _todos = await getTodosUseCase.call();
    notifyListeners();
  }
}
```

상태 갱신을 수신해 사용자 인터페이스 (UI)의 렌더링을 처리한다.

```dart
class TodoListScreen extends StatelessWidget {
  final TodoState todoState;

  new({super.key, required this.todoState}){
    todoState.getTodos();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Todo List')),
      body: ListenableBuilder(
          listenable: todoState,
          builder: (context, child) {
            return ListView.builder(
              itemBuilder: (context, index) => Text(todoState.todos[index].title),
              itemCount: todoState.todos.length,
            );
          }
      ),
    );
  }
}
```

이제 모든 작업이 완료되었으므로 애플리케이션을 실행할 수 있다.

```dart
void main() {
  runApp(
    MaterialApp(
      // 적절한 종속성 주입 라이브러리를 사용해야 함
      home: TodoListScreen(
        getTodosUseCase: GetTodosUseCase(
          todoRepository: TodoRepositoryImpl(
            localDataSource: LocalTodoDataSource(),
            remoteDataSource: RemoteTodoDataSource(),
          ),
        ),
      ),
    ),
  );
}
```

계층화된 아키텍처를 살펴봤으니 이제 플러터에서 클린 아키텍처가 어떻게 작동하는지 이해하기가 더 쉬워졌을 것이다. 이는 애플리케이션에서 패턴을 구현할 때 훌륭한 선택지를 제공한다.