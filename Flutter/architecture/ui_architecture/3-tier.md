# 3계층

3계층 아키텍처는 플러터 애플리케이션 개발의 기본 패턴으로 코드와 기능의 구조적인 접근 방식을 제공한다. 이 아키텍처는 세 개의 주요 계층으로 나뉜다.

1. **프레젠테이션 (UI) 계층**: 이 계층은 주로 사용자 인터페이스를 다룬다. 플러터는 시각적 요소와 사용자 상호작용을 정의하는 위젯과 화면으로 구성된다. 프레젠테이션
   계층은 사용자에게 정보를 표시하고 사용자 입력을 캡처해 이를 비즈니스 로직 게층으로 전달한다.
2. **비즈니스 로직 계층**: 도메인 계층으로도 불리며 애플리케이션의 핵심 비즈니스 로직을 포함한다. 이 계층은 프레젠테이션 계층에서 받은 데이터를 처리하고, 비즈니스
   규칙과 유효성 검사를 적용하며, 데이터 계층과 통신해 데이터 지속성이나 추가 처리를 수행한다. 이는 프레젠테이션 계층과 데이터 계층을 분리해 사용자 인터페이스와 데이터 처리
   로직을 분리한다.
3. **데이터 계층**: 데이터 관리가 이루어지는 하위 계층이다. 여기에는 데이터 지속성, 검색, 데이터 소스 (예: 데이터베이스, 네트워크 호출, API)가 포함된다.
   데이터 계층은 데이터의 출처를 추상화해 비즈니스 로직 계층과 프레젠테이션 계층이 데이터가 저장되거나 검색되는 방법을 알 필요가 없도록 한다.

일반적으로 모든 계층은 폐쇄형으로 상위 계층이 두 계층 아래의 계층에 직접 접근할 수 없다.

플러터에서 3계층 아키텍처를 구현하면 다음과 같은 여러 가지 이점이 있다.

- **관심사 분리**: 각 계층에 고유한 책임이 있으므로 코드베이스가 더 조직화되고 유지보수와 확장이 수월해진다.
- **더 쉬운 테스트 및 디버깅**: 관심사가 분리되므로 개별 애플리케이션 부분을 테스트하고 디버깅하기가 더 쉬워진다.
- **유연성**: UI를 변경하거나 데이터 소스를 수정해도 계층 간 인터페이스가 일관성을 유지하는 한 애플리케이션의 나머지 부분에 미치는 영향이 최소화된다.

프레젠테이션, 비즈니스 로직, 데이터 계층을 분리하는 방식은 애플리케이션 아키텍처에서 표준적인 접근 방식이지만 소규모 애플리케이션에서 가장 효과적이다. 애플리케이션이 커지고 각
계층이 복잡해질수록 모듈화가 추가적으로 필요하다. 특히 대규모 시스템에서는 프레젠테이션-비즈니스 로직-데이터 구조에 엄격히 따르기보다는 다른 모듈과 계층을 도입해야 할 수도 있다.
이 패턴의 장점은 이러한 유연성에 있다.

**저장소 _repository_** 패턴은 3계층 패턴에서 영감을 받았다. 이 패턴은 매우 간단하며 쉽게 구현할 수 있고 이해하기 쉬우며 다양한 규모의 플러터 애플리케이션에 맞게
확장할 수 있다.

플러터 애플리케이션의 계층 구조를 설계할 때 효과적이고 유지보수 가능한 디자인을 보장하려면 몇 가지 중요한 원칙을 따라야 한다.

1. **명확하게 정의된 데이터 계층**: 데이터 소스와 영구 저장소를 관리하는 잘 구조화된 데이터 계층을 설정해야 한다. 이 계층은 데이터베이스, 네트워크 서비스 및 기타 데이터
   제공자와 상호작용한다.
2. **명확하게 정의된 프레젠테이션 계층**: UI와 사용자 상호작용에 초점을 맞춘 독립된 프레젠테이션 계층을 개발해야 한다. 이 계층은 정보를 표시하고 플러터의 강력한 위젯
   시스템을 활용해 사용자 입력에 반응해야 한다.
3. **계층 간 접근 규칙**: 서로 다른 계층이 어떻게 상호작용할지에 관한 명확한 접근 프로토콜을 정의해야 한다. 계층 상호작용의 기본 개념을 참고해 통신이 조직적이고 사전에
   정의된 경로를 따르게 해야 한다.
4. **불변성과 단일 진실 공급원 _single source of truth_ (SSOT)**: 단일 진실 공급원 원칙은 데이터 관리에서 중요한 개념으로, 데이터가 한 곳에서만
   수정되고 관리되도록 하는 아키텍처 방식을 지칭한다. 단일한 데이터 출처와 불변의 데이터 저장소를 유지함으로써 예기치 않은 부작용을
   방지할 수 있다. 이는 데이터가 특정 계층에 의해서만 수정되도록 하며 스레드 안정성과 성능을 높이는 데 기여한다.
5. **컴포넌트 역할의 명확화**: 아키텍처 내 각 컴포넌트의 역할을 명확히 정의해야 한다. 예를 들어 저장소는 데이터 작업을 관리하고 서비스는 비즈니스 로직을 처리하며 상태
   관리자는 UI 컴포넌트의 상태 관리와 데이터 검색을 담당해야 한다. UI 위젯은 주로 상태 관리자와 상호작용해 데이터를 처리해야 한다.
6. **과도한 복잡성 피하기**: 아키텍처 디자인에서는 단순함을 유지하는 것이 중요하다. 기본적인 구조로 시작하고 필요할 때만 추가 게층이나 복잡성을 도입해야 한다. 너무 일찍
   복잡성을 추가하면 기술 부채가 발생해 애플리케이션을 유지하고 발전시키기 어려울 수 있다.
7. **폴더 구조**: 일반적으로 계층은 폴더 구성을 통해 드러난다. 폴더는 기능 우선 _feature-first_ 방식이거나 역할 우선 _function-first_ 방식일 수
   있다.

```text
// 기능 우선 폴더 구조

lib/
   common/
      widgets
      themes
      settings
      utils/
   constants
   localization
   features/
      profile/
         presentation/
            widgets
            state
         business/
            usecase
         data/
            repository
            data
      setting
      cart
   routing
```

```text
// 계층 우선 폴더 구조
lib/
   common/
      widgets
      themes
      settings
      utils
   constants
   localization
   presentation/
      widgets/
         profile
         setting
      state/
         profile
         setting
   business/
      usecase
   data/
      repository
      data
   routing
```

폴더 구조를 선택할 때는 애플리케이션, 팀, 아키텍처 패턴을 고려해야 한다.

이제 의존성이나 패키지 없이 3계층 저장소 아키텍처 패턴을 플러터 할 일 _todo_ 애플리케이션으로 구현해보며 각 계층과 상호작용을 자세히 설명해보겠다.

## 데이터 계층

```dart
// local_datasoruce.dart
class LocalTodoDataSource implements TodoRepository {
  @override
  Future<void> addTodo(TodoDataModel todo) => throw UnimplementedError();

  @override
  Future<void> deleteTodo(String id) => throw UnimplementedError();

  @override
  Future<List<TodoDataModel>> fetchTodos() {
    return Future.delayed(
      const Duration(seconds: 5),
          () =>
      List<TodoDataModel>.generate(
        10,
            (index) =>
            TodoDataModel(
              id: index,
              title: 'Todo $index',
              isCompleted: false,
              createdAt: DateTime.now().toLocal().toIso8601String(),
              updatedAt: DateTime.now().toLocal().toIso8601String(),
            ),
      ),
    );
  }

  @override
  Future<void> updateTodo(TodoDataModel todo) => throw UnimplementedError();
}

// remote_datasource.dart
class RemoteTodoDataSource implements TodoRepository {}
```

TodoDataModel은 할 일 항목의 데이터 구조를 나타내며, JSON의 양방향 변환을 위한 메서드를 포함한다. 이 데이터 모델은 계층 내에 존재한다.

```dart
// todo_data_model
class TodoDataModel {
  final int id;
  final String title;
  final String? createdAt, updatedAt;
  final bool isCompleted;

  new({
    required this.id,
    required this.title,
    this.createdAt,
    this.updatedAt,
    this.isCompleted = false,
  });

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'title': title,
      'createdAt': createdAt,
      'updatedAt': updatedAt,
      'isCompleted': isCompleted,
    };
  }

  factory TodoDataModel.fromJson(Map<String, dynamic> json) {
    return TodoDataModel(
      id: json['id'],
      title: json['title'],
      createdAt: json['createdAt'],
      updatedAt: json['updatedAt'],
      isCompleted: json['isCompleted'],
    );
  }


}

```

_TodoRepositoryImpl은 TodoRepository 인터페이스의 구체적인 구현체다. 이 클래스는 데이터를 로컬 데이터 소스에서 가져올지 원격 데이터 소스에서 가져올지를
결정한다. 이 파일에서는 todoRepositoryInstance라는 전역 변수를 만들어 의존성 주입 _dependency injection_ (DI)에 사용했다. 전역 변수를
사용한 의존성 주입은 좋은 관행으로 간주하지 않지만 외부 패키지 없이 코드를 단순하게 유지하려고 이렇게 구현했다. 이 방식으로 불필요한 복잡성 없이 각 계층의 구현을 더 잘 이해할
수 있다. 이 코드는 플러터의 기본 기능만을 사용해 구현되었다.

```dart
// 모든 저장소와 데이터 소스가 공통 인터페이스를 공유하도록 하는 추상 인터페이스
abstract interface class TodoRepository {
  Future<List<TodoDataModel>> fetchTodos();

  Future<void> addTodo(TodoDataModel todo);

  Future<void> deleteTodo(String id);

  Future<void> updateTodo(TodoDataModel todo);
}

// 이 예제에서는 의도적으로 비공개 클래스를 사용했지만
// 실제로는 이 클래스를 노출하는 것은 바람직하지 않음
class _TodoRepositoryImpl implements TodoRepository {
  final LocalTodoDataSource localDataSource;
  final RemoteTodoDataSource remoteDataSource;

  new({required this.localDataSource, required this.remoteDataSource});

  @override
  Future<void> addTodo(TodoDataModel todo) async {
    // 로컬 및 원격 데이터 원본을 결하바는 로직 구현
  }

  @override
  Future<void> deleteTodo(String id) async {
    // 로컬 및 원격 데이터 원본을 결하바는 로직 구현
  }

  @override
  Future<void> updateTodo(TodoDataModel todo) async {
    // 로컬 및 원격 데이터 원본을 결하바는 로직 구현
  }

  @override
  Future<List<TodoDataModel>> fetchTodos() async {
    try {
      return await remoteDataSource.fetchTodos();
    } catch (e) {
      return localDataSource.fetchTodos();
    }
  }
}

// 일반적으로 이런 전역 변수는 싱글톤이거나
// 의존성 주입 프레임워크를 사용해야 함
final todoRepositoryInstance = _TodoRepositoryImpl(
  localDataSource: LocalTodoDataSource(),
  remoteDataSource: RemoteTodoDataSource(),
);

```

## 도메인 계층 - 비즈니스 로직

Todo는 TodoDataModel을 확장해 (제목에서 짧은 문자열을 추출하는 등의) 도메인 특화된 로직을 추가한다. 이 모델은 프레젠테이션 계층에서 주로 사용한다. 일반적으로
데이터 모델과 도메인 모델을 분리하는 것이 좋지만 이 애플리케이션에서는 데이터 모델과 도메인 모델이 모든 속성을 공유하므로 이를 확장해 도메인 로직을 추가했다.

```dart
// 비즈니스 로직이 포함된 도메인 모델
// 모델 (엔티티) 클래스
class Todo extends TodoDataModel {
  final String slug;

  new({
    required super.id,
    required super.title,
    super.isCompleted,
    // 제목에서 url 만들기 도메인 로직
    required this.slug,
  });

  //도메인에 대한 비즈니스 로직을 여기에 추가
  factory Todo.fromDataModel(TodoDataModel model) {
    return Todo(
      id: model.id,
      // 프레젠테이션 계층으로 전달되기 전에
      // 여기에서 데이터 게층의 데이터를 조작할 수 있음
      title: ValidatorUseCases.text(model.title),
      // 예를 들어 slug값으로 새로운 값을 호출할 수 있음
      slug: ValidatorUseCases.slugify(model.title),
      isCompleted: model.isCompleted,
    );
  }

  TodoDataModel toDataModel() {
    return TodoDataModel(id: id, title: title, isCompleted: isCompleted);
  }
}

```

TodoUseCases는 할 일과 관련된 비즈니스 작업 (예: 할 일 목록 가져오기)을 정의한다. _TodoUseCases는 TodoRepository를 사용해 이러한 작업을
구현한다. 여기에서 데이터 계층에 접근할 수 있다. todoUseCasesInstance라는 전역 변수를 만들어 프레젠테이셔 계층에서 사용할 수 있도록 했다. 최선의 방법은 아닐
수 있지만 계층과 구성 요소 간의 올바른 관계를 보여주는 데 목적이 있다.

```dart
// 중복되는 것처럼 보이지만 실제 구현에서
// 인스턴스의 전역 변수를 생성하고 있으므로
// 대신 인터페이스를 프레젠테이션 계층에 노출하고자 함
abstract interface class TodoUseCase {
  Future<List<Todo>> getTodos();

  Future<void> addTodo(Todo todo);
}

// 구체적인 구현
class _TodoUseCases implements TodoUseCase {
  // 데이터 계층에서 저장소에 대한 종속성
  final TodoRepository repository;

  new({required this.repository});

  @override
  Future<void> addTodo(Todo todo) {
    // 여기에 비즈니스 관련 로직 추가
    final todoDataModel = todo.toDataModel();
    return repository.addTodo(todoDataModel);
  }

  @override
  Future<List<Todo>> getTodos() async {
    // 데이터 계층 메서드 호출
    final todos = await repository.fetchTodos();
    // 여기에 비즈니스 관련 로직 추가
    // 예를 들어 fromDataModel에는 도메인 로직이 포함됨
    return todos.map((todo) => Todo.fromDataModel(todo)).toList();
  }
}

// 일반적으로 싱글톤 객체이거나
// 종속성 주입 프레임워크를 사용해야 함
final todosUseCasesInstance = _TodoUseCases(repository: todoRepositoryInstance);
```

ValidatorUseCases는 텍스트 입력을 정제하고 slug를 생성하는 등의 정적 데이터 검증과 변환 메서드를 제공한다. 이는 예시로 제공되었지만 UseCase는 관련 파일과
클래스로 분리하는 것이 바람직하다.

```dart
class ValidatorUseCases {
  static String text(String text) {
    return text.trim();
  }

  // 비즈니스 로직 방법의 예시이며
  // 실제 코드에선 권장되지 않음
  static String slugify(String input) {
    // 소문자로 치환 및 비알파벳 문자 치환
    final noAlphanumeric = RegExp(r'[^a-z0-9\s-]');
    final normalized = input.toLowerCase().replaceAll(noAlphanumeric, '-');
    // 빈 공간을 제거하며
    // 연속된 중앙선을 하나로 치환
    final trimmed = normalized.trim().replaceAll(RegExp(r'[-{2,}]'), '-');
    // 필요에 따라 남은 공백을 하이픈으로 변환 (선택 사항)
    final hyphenatedSpaces = trimmed.replaceAll(' ', '-');
    return hyphenatedSpaces;
  }
}
```

## 프레젠테이션 계층

TodoState는 UI 상태의 구조를 정의하는 추상 클래스다. _TodoState는 UI 상태를 관리하고 도메인 계층과 소통해서 할 일 목록을 가져오는 구체적인 구현체다. 이전에
언급한 것과 같은 이유로 화면 구현에 전달하려고 todoStateInstance라는 전역 변수를 생성ㄹ했다. 플러터의 내장 기능인 ChangeNotifier를 사용하며 이 아키텍처
패턴에도 여전히 잘 작동한다.

```dart
abstract class TodoState extends ChangeNotifier {
  List<Todo> get todos;

  Future<void> getTodos();
}

class _TodoState extends TodoState {
  TodoUseCases todoUseCases;

  new(this.todoUseCases);

  List<Todo> _todos = [];

  @override
  Future<void> getTodos() async {
    _todos = await todoUseCases.getTodos();
    notifyListeners();
  }

  @override
  List<Todo> get todos => _todos;
}

// 일반적으로 싱글톤 객체이거나 의존성 주입 프레임워크를 사용해야 함
final TodoState todoStateInstance = _TodoState(todosUseCasesInstance);
```

TodoListScreen은 TodoState와 상호작용해 할 일 목록을 표시하는 StatelessWidget 이다. 초기화 시 데이터를 가져오고 상태가 변경될 때 UI를 다시
빌드한다. TodoState notifier에서의 변화를 추적하고 UI를 다시 빌드하는 데 ListenableBuilder를 활용한다.

```dart
class TodoListScreen extends StatelessWidget {
  final TodoState todoState;

  new({super.key, required this.todoState}) {
    todoState.getTodos(); // <--
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Todo List')),
      body: ListenableBuilder(
        // <--
        listenable: todoState,
        builder: (context, child) =>
            ListView.builder(
              itemBuilder: (context, index) => Text(todoState.todos[index].title),
              itemCount: todoState.todos.length,
            ),
      ),
    );
  }
}
```

main함수
```dart
void main() {
  runApp(MaterialApp(home: TodoListScreen(todoState: todoStateInstance)));
}
```

이 예제의 주요 목적은 서로 다른 계층이 어떻게 상호작용하는지를 이해하는 것이다. 의존성 주입을 관리하는 데 패키지를 사용하거나 더 스마트한 UI 상태 관리를 선택할 수 있다.
가장 큰 장점은 상태 관리를 다른 방법으로 대체하려 할 때, 상태를 빌드하는 UI 섹션과 ChangeNotifier를 사용하는 상태 구현 부분 외에는 수정할 필요가 없다는 것이다.
지속해서 강조했듯이 상태 관리는 아키텍처 단일 구성 요소일 뿐이다. 아키텍처를 잘 계획했다면 이를 다른 방식으로 쉽게 대체할 수 있다.

이 아키텍처는 관심사를 명확히 분리해 각 계층이 자신의 특정한 책임에 집중하도록 한다. 도메인 계층은 비즈니스 로직과 데이터 변환을 처리하고, 데이터 계층은 데이터를 가져오고
영속성을 관리하며, 프레젠테이션 계층은 UI 렌더링과 사용자 상호작용에 대응한다. 이러한 설정은 애플리케이션의 유지보수성, 테스트 용이성, 확장성을 향상한다.