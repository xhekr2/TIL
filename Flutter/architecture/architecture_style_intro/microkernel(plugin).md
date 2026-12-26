# 마이크로커널 (플러그인) 아키텍처

마이크로커널 아키텍처는 플러그인 아키텍처라고도 하며 최소한의 기능만 있는 핵심 시스템 (마이크로커널)을 플러그인으로 구현된 확장 기능과 특징에서 분리하는 스타일이다. 이 아키텍처는
유연성과 확장성이 뛰어나 핵심 시스템을 변경하지 않고도 플러그인을 추가하거나 제거하므로 애플리케이션을 쉽게 수정하고 확장할 수 있다.

이 아키텍처의 주요 구성 요소는 마이크로커널이라는 핵심 시스템과 플러그인이다.

- **마이크로커널**: 아키텍처의 핵심으로 기본적인 작업과 플러그인 관리를 담당한다. 핵심 프로세스를 처리하고 플러그인에 공통 서비스를 제공한다.
- **플러그인**: 마이크로커널에 추가해 기능을 확장하는 모듈이나 구성 요소다. 이들은 보통 독립적으로 개발되며 런타임에 동적으로 불러오고 사용하지 않을 때 제거할 수 있다.

브라우저나 IDE를 포함한 많은 제품에서 이 아키텍처 스타일을 봤을 것이다. 이 스타일을 사용하면 다음과 같은 이점이 있다.

- **유연성 및 확장성**: 핵심 시스템을 수정하지 않고도 새로운 기능을 플러그인으로 추가할 수 있으므로 시스템의 적응을 용이하게 한다.
- **유지보수성**: 핵심 기능과 확장 기능이 분리되어 유지보수와 업그레이드가 간소화된다.
- **사용자화**: 사용자가 필요에 따라 설치할 플러그인을 선택할 수 있는 커스텀 솔루션을 사용할 수 있다.

마이크로커널 (플러그인) 아키텍처에서는 공통으로 레지스트리와 컨트렉트를 사용한다. 이러한 요소는 마이크로커널과 플러그인 간의 상호작용을 용이하게 해서 전체 시스템이 원활히 통합되고
동작하게 한다.

**레지스트리**는 다음과 같다.

- 레지스트리는 아키텍처에서 중앙 디렉토리 역할을 한다. 사용 가능한 플러그인과 그 기능을 추적한다. 플러그인이 시스템에 로드되면 레지스트리에 플러그인 자신을 등록하며 제공하는
  기능이나 인터페이스, 서비스에 관한 정보를 제공한다.
- 마이크로커널과 다른 플러그인이 다양한 플러그인에서 제공하는 기능을 검색하고 액세스할 수 있는 조회 서비스 역할을 한다. 이러한 설정 덕분에 핵심 시스템을 중단하지 않고도
  플러그인을 동적으로 추가하거나 제거할 수 있다.

**컨트렉트**는 다음과 같다.

- 컨트렉트는 흔히 인터페이스나 추상 클래스로 정의되며 플러그인이 구현해야 하는 일련의 메서드와 속성을 지정한다. 마이크로커널과 플러그인 간의 공식 컨트렉트를 수립하여 핵심
  시스템과 상호작용하는 방식을 자세히 설명한다.
- 이러한 컨트렉트를 준수함으로써 플러그인은 마이크로커널과의 호환성을 보장해 플러그인이 일관되게 작동하고 통신하게 한다. 컨트렉트는 시스템의 전반의 일관성과 표준화를 토대로
  플러그인이 예상되는 프로토콜과 데이터 형식을 준수하게 한다.

이 둘을 함께 사용하면 핵심 시스템의 무결성이나 안정성을 떨어뜨리지 않고도 새로운 기능을 원활하게 통합하는 유연하고 체계적인 시스템을 구현할 수 있다. 이 설정은 모듈성, 확장성,
유지보수성이 주요 요구사항인 환경에 특히 유용하다.

이 스타일을 플러터에 직접 적용하면 복잡성이 다소 높아질 수 있다. 그렇지만 이 아키텍처에서 특정 개념들을 빌려 플러터 애플리케이션 개발에 적용할 수 있다. 한 가지 시나리오를
예로 들어 어떻게 사용할 수 있는지 설명해 보면, 여러 팀이 값을 지닌 스트림 (전체 기능 소유)으로 서로 다른 화면에서 작업하는 애플리케이션을 만든다고 가정할 때 각 팀은
처음부터 끝까지 설계하고 개발하는 모듈을 완벽하게 제어할 수 있어야 한다. 가상의 전자 상거래 애플리케이션을 기반으로 플러터의 동적 기능을 사용한 간략한 예시는 다음과 같다.

## 마이크로커널 정의

마이크로커널은 애플리케이션의 기반 요소다. 네트워크 요청이나 사용자 인증, 기본 UI 엘리먼트와 같은 핵심 기능을 처리한다.

```dart
class MicroKernel {
  void authenticateUser() {
    // 사용자 인증 처리
  }

  void initializeCoreUI() {
    // 핵심 UI 구성 요소 초기화
  }
// 기타 핵심 기능
}
```

## 플러그인 컨트렉트 생성

모든 플러그인이 구현해야 하는 인터페이스를 정의한다. 이렇게 하면 마이크로커널이 플러그인과 일관된 방식으로 상호작용할 수 있다.

```dart
abstract class PluginInterface {
  void load();

  Widget buildWidget();
// 기타 필요한 메서드
}
```

## 플러그인 구현

PluginInterface를 구현하는 별도의 클래스로 플러그인을 개발한다. 각 플러그인은 제품 카테고리 같은 기능을 나타낼 수 있다.

```dart
class ElectronicsPlugin implements PluginInterface {
  @override
  void load() {
    // 리소스, 데이터 등을 로드
  }

  @override
  Widget buildWidget() {
    return ElectronicsWidget();
  }
}

class ClothingPlugin implements PluginInterface {
  @override
  void load() {
    // 리소스, 데이터 등을 로드
  }

  @override
  Widget buildWidget() {
    return ClothingWidget();
  }
}

// 기타 플러그인 구현
```

## 레지스트리 및 동적 로딩

레지스트리는 사용 가능한 활성 플러그인을 추적한다. 사용자 작업이나 애플리케이션 상태에 따라 플러그인을 불러오거나 제거할 수 있다.

```dart
class PluginRegistry {
  List<PluginInterface> _availablePlugins = [
    ElectronicsPlugin(),
    ClothingPlugin(),
  ];

  List<PluginInterface> _activePlugins = [];

  void activatePlugin(PluginInterface plugin) {
    plugin.load();
    _activePlugins.add(plugin);
  }

  void deactivatePlugin(PluginInterface plugin) =>
      _activePlugins.remove(plugin);

  List<Widget> getActivePluginWidgets() =>
      _activePlugins.map((p) => p.buildWidget()).toList();
}
```

## 플러터 애플리케이션과 통합

사용자의 상호작용이나 선택에 따라 기본 애플리케이션에서 레지스트리를 사용해 플러그인을 관리할 수 있다.

```dart
class MyApp extends StatelessWidget {
  final PluginRegistry _registry = PluginRegistry();

  @override
  Widget build(BuildContext context) {
    // 예: 사용자 선택에 따라 'ElectronicsPlugin'을 활성화
    _registry.activatePlugin(ElectronicsPlugin());

    return MaterialApp(
      home: Scaffold(
        body: Column(children: _registry.getActivePluginWidgets()),
      ),
    );
  }
}
```

이 예제에서는 플러터의 마이크로커널 (플러그인) 아키텍처의 기본 구조를 제공한다. Microkernel 클래스는 핵심적인 애플리케이션 기능을 처리하고,
PluginInterface는 플러그인에 대한 컨트렉트를 정의하며, PluginRegistry는 플러그인을 관리한다. 각 플러그인은 필요에 따라 활성화하거나 비활성화해 UI에
반영할 수 있다.

플러터 애플리케이션에서 라우터를 레지스트리의 일부로 사용하는 방법이 훨씬 더 유연하다. 다른 예를 들어보겠다.

## 메인 애플리케이션

메인 애플리케이션은 애플리케이션 구성에 따라 로드할 플러그인을 초기화하고 결정한다. 또한 전체 애플리케이션에 대한 라우팅을 설정한다.

```dart
// ProfilePlugin과 SettingsPlugin 상상해보자.
// 각각 독립적인 패키지로 추가되었거나
// 동일한 장소소 낸의 내부 패키지인 경우를 상상해보자.
void main() {
  final appConfig = {
    // <--
    'loadProfile': true,
    'loadSettings': true,
  };
  if (appConfig['loadProfile']!) {
    // <--
    ProfilePlugin().register();
  }
  if (appConfig['loadSettings']!) {
    // <--
    SettingsPlugin().register();
  }
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Plugin Demo',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const HomePage(),
      onGenerateRoute: RouterRegistry.generateRoute,
    );
  }
}

class HomePage extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Plugin Demo Home')),
      body: Center(
        child: Column(
          mainAxisSize: .min,
          children: [
            ElevatedButton(
              onPressed: () => Navigator.of(context).pushNamed('/profile'),
              child: const Text('Go to Profile'),
            ),
            ElevatedButton(
              onPressed: () => Navigator.of(context).pushNamed('/settings'),
              child: const Text('Go to Settings'),
            ),
          ],
        ),
      ),
    );
  }
}
```

이와 같이 appConfig 설정 하나만으로 핵심 로직 (core)에서 특정 플러그인을 떼었다 붙였다 할 수 있다. 물론 위의 예제는 간단해서 변경 사항을 적용하려면 애플리케이션을
재시작해야만 한다. 하지만 이 구조는 얼마든지 더 똑똑한 방식으로 발전시킬 수 있다.

## 레지스트리 생성

RouterRegistry 클래스는 다양한 플러그인에서 등록한 라우팅 경로들을 관리하는 핵심 역할을 한다.

```dart
class RouterRegistry {
  static final Map<String, WidgetBuilder> _routes = {};

  static void registerRoute(String routeName, WidgetBuilder builder) =>
      _routes[routeName] = builder;

  static Route<dynamic> generateRoute(RouteSettings settings) {
    if (_routes.containsKey(settings.name)) {
      return MaterialPageRoute(builder: _routes[settings.name]!);
    } else {
      return MaterialPageRoute(
        builder: (_) =>
            Scaffold(
              body: Center(child: Text('No route defined for ${settings.name}')),
            ),
      );
    }
  }
}
```

## 추상 컨트렉트 (플러그인 인터페이스) 정의

모든 플러그인이 구현해야 하는 메서드를 선언하는 추상 클래스를 만든다. 이 클래스는 플러그인 클래스가 충족해야 하는 컨트렉트의 역할을 한다.

```dart
abstract class PluginContract {
  void register();
// 여기에 다른 공통 메서드를 추가할 수 있음
}
```

## 플러그인에서 컨트렉트 구현

새로 생성된 추상 클래스 PluginContract를 구현하도록 ProfilePlugin과 SettingsPlugin을 수정한다.

```dart
class ProfilePlugin implements PluginContract {
  @override
  void register() {
    RouterRegistry.registerRoute('/profile', (context) => const ProfilePage());
  }
}

class ProfilePage extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Profile')),
      body: const Center(child: Text('This is the profile page!')),
    );
  }
}

class SettingsPlugin implements PluginContract {
  @override
  void register() {
    RouterRegistry.registerRoute(
      '/settings',
          (context) => const SettingsPage(),
    );
  }
}

class SettingsPage extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Settings')),
      body: const Center(child: Text('This is the settings page!')),
    );
  }
}
```

이 개념적 프레임워크는 플러터 애플리케이션의 특정 요구사항에 따라 확장되거나 개선될 수 있다.

핵심과 플러그인 간의 컨트렉트를 확장하는 방법을 보여주자면 공통 애널리틱스 서비스를 사용한다고 가정할 때, AnalyticsService에 대한 참조를 포함하도록
PluginContract를 업데이트한다.

```dart
abstract class PluginContract {
  late final AnalyticsService analyticsService;

  void register();

  void setAnalyticsService(AnalyticsService service) =>
      analyticsService = service;
// 기타 공통 메서드 및 속성
}
```

이제 모든 플러그인은 핵심 시스템에서 제공하는 AnalyticsService에 등록하고 접근해야 한다.

```dart
class ProfilePlugin implements PluginContract {
  @override
  void register() {
    RouterRegistry.registerRoute('/profile', (context) => const ProfilePage());
  }

  @override
  late final AnalyticsService analyticsService;

  @override
  void setAnalyticsService(service) => analyticsService = service;
}
```

플러그인을 초기화할 때 핵심 시스템은 각 플러그인에 분석 서비스를 제공해야 한다.

```dart
void main() {
  final appConfig = {'loadProfile': true, 'loadSettings': true};
  final analyticsService = AnalyticsService();
  if (appConfig['loadProfile']!) {
    final profilePlugin = ProfilePlugin()
      ..register()
      ..setAnalyticsService(analyticsService);
  }
  if (appConfig['loadSettings']!) {
    SettingsPlugin().register();
  }
  runApp(const MyApp());
}
```

이러한 방식에서 핵심 시스템은 각 플러그인에 AnalyticsService를 인스턴스화하고 제공한다. 그러면 플러그인은 이 서비스를 사용해 이벤트를 추적하거나 다른 분석 관련
작업을 수행할 수 있게 된다.

여기에서 '플러그인에 아키텍처 패턴을 어떻게 적용할까?' 라는 질문이 생길 수 있는데, 이에 답할 때 고려해야 할 사항이 여러 가지 있다. 예를 들어 모든 팀이 모든 플러그인에서
동일한 아키텍처 패턴 원칙과 공통 모범 사례를 따르기로 합의할 수 있다. 그러나 플러그인이 컨트렉트를 준수하면 내부 구현은 원하는 대로 처리할 수 있다.

하나의 애플리케이션에서 여러 플러그인을 각기 다른 패턴으로 개발하는 방식은 바람직하지 않다. 따라서 플러그인을 개발하는 모든 팀은 서로 합의한 공통 패턴, 모범 사례, 규칙과
가이드라인을 따라야 한다. 일반적으로 큰 규모의 회사에는 모든 팀에서 사용할 도구와 가이드라인을 개발하는 인프라 팀이나 지원 팀이 있어 일관성을 유지하기가 더 쉽다.