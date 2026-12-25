# 컴포지트 패턴

플러터에서 컴포지트 디자인 패턴은 객체를 부분과 전체 계층 구조의 트리 구조를 만드는 구조적 패턴이다.
이 패턴은 개별 객체와 객체들의 조합 객체를 동일하게 취급할 수 있게 하므로 플러터의 위젯 중심 설게에 특히 유용하다.

## 개념과 설계 고려 사항

- **구성 요소의 일관된 처리**: 컴포지트 패천의 핵심 아이디어는 개별 객체와 객체의 조합 객체를 동일한 방식으로 처리하는 것이다. 객체들은 트리 구조로 표현함으로써 이를 달성한다.
- **트리 구조 설계**: 이 패턴은 구성 요소를 개별 객체 (리프)나 그룹 객체 (컴포지트)로 나눠 트리 계층 구조를 구성한다.
- **유연성을 통한 단순화**: 컴포지트 패턴은 모든 객체를 동일하게 다루어 구조를 단순화한다는 장점이 있다. 하지만 이러한 접근은 때로 지나친 단순화로 이어져 결국 특정 객체가
  호환되는지 확인하려면 런타임 검사에 의존해야 하는 단점을 낳기도 한다.
- **컴포넌트 인터페이스**: 리프 (개별 객체)와 컴포지트 (복합 객체)가 모두 준수하는 공통 규약이다. 이 덕분에 사용자는 객체가 단일 요소인지 그룹인지 신경 쓸 필요 없이 동일한
  방식으로 연산을 적용한다.

## 플러터에 적용하기

플러터에서 컴포지트 패턴은 개별 위젯과 위젯 그룹을 유사하게 처리해 복잡한 UI 구조를 만들게 해준다. 컴포지트 패턴의 일반적인 적용 사례로는 하위 메뉴가 포함된 메뉴를 만드는
것이 있다.

```dart
abstract interface class MenuItem implements Widget {
  // 모든 하위 메뉴를 탭하면 열리도록
  void expand(bool expanded);
}

// 리프 노드
class SimpleMenuItem extends StatelessWidget implements MenuItem {
  final String title;
  final Function() action;

  const new({super.key, required this.title, required this.action});

  @override
  void expanded(_) {} // 리프 노드는 아무것도 하지 않음

  @override
  Widget build(BuildContext context) =>
      ListTile(title: Text(title), onTap: action);
}

// 복합 노드
class SubMenu extends StatefulWidget implements MenuItem {
  final String title;
  final bool expandAll;
  final List<MenuItem> children;
  bool childrenExpanded = false;

  const new({
    super.key,
    required this.title,
    required this.children,
    this.expandAll = false
  });

  @override
  void expand(expanded) {
    childrenExpanded = expanded;
    for (final child in children) {
      child.expand(expanded);
    }
  }

  @override
  State<SubMenu> createState() => SubMenuState();
}

class SubMenuState extends State<SubMenu> {
  @override
  Widget build(BuildContext context) {
    return ExpansionTile(
      title: Text(widget.title),
      initiallyExpanded: widget.childrenExpanded,
      onExpansionChanged: widget.expandAll ? widget.expand : null,
      children: widget.children,
    );
  }
}

class MenuApp extends StatelessWidget {
  const new({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      children: [
        SimpleMenuItem(
            title: 'Edit',
            action: () => print('Edit')
        ),
        SubMenu(
          title: 'File',
          children: [
            SimpleMenuItem(
                title: 'New',
                action: () => print('New File')
            ),
            SubMenu(
              // 탭하면 모든 하위 메뉴가 열림
              expandAll: true,
              title: 'Recent Files',
              children: [
                SimpleMenuItem(
                  title: 'File1.txt',
                  action: () => print('open File1.txt'),
                ),
                SubMenu(
                  title: 'Submenu inn submenu',
                  children: [
                    SimpleMenuItem(
                      title: 'New',
                      action: () => print('New File'),
                    ),
                    SubMenu(
                      title: 'Archive',
                      children: [
                        SimpleMenuItem(
                          title: 'file.zip',
                          action: () => print('file.zip'),
                        ),
                      ],
                    ),
                  ],
                ),
              ],
            ),
          ],
        ),
      ],
    );
  }
}
```

여기서 `SimpleMenuItem`은 개별 객체이고, `SubMenu`는 여러 `MenuItem` 객체를 그룹화하는 그룹 객체이다. 플러터에서는 상속보다
`StatelessWidget`과 `StatefulWidget`으로 UI를 구성하는 방식을 선호한다.

## 주의 사항

- 지나친 단순화: 컴포지트는 때때로 객체 그룹에 추가할 수 있는 항목에 제약을 가하기 어려울 정도로 구조를 단순화한다.
- 잠재적인 거대한 계층화: 주의 깊게 다루지 않으면 객체가 하위 객체 모음을 포함할 때 컴포지트 구조가 커지고 다루기 어려워진다.

## 플러터/다트에서 테스트하기

컴포지트 패턴을 적용한 코드는 개별 객체와 개별 객체의 조합이 기대한 대로 동작하는지 테스트한다.

```dart
void main() {
  testWidgets(
    'Submenu should display its title and child items',
    (WidgetTester tester) async {
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: SubMenu(
              title: 'Test Submenu',
              children: [
                SimpleMenuItem(title: 'Child Item', action: () {}),
              ],
            ),
          ),
        ),
      );
      
      // 서브 메뉴 제목이 표시되는지 확인
      expect(find.text('Test Submenu'), findsOneWidget);
      
      // 서브 메뉴를 확장해 자식 항목 확인
      await tester.tap(fint.text('Test Submenu'));
      await tester.pumpAndSettle();
      
      // 자식 항목이 표시되는지 확인
      expect(find.text('Child Item'), findsOneWidget);
    }
  );
  
  // 서브 메뉴와 다른 컴포넌트에 대한 추가 테스트
}
```

이 테스트는 `Submenu`가 `SimpleMenuItem` 위젯 그룹에 렌더링하는지 확인함으로써 플러터 애플리케이션에서 컴포지트 패턴의 효과르 검증한다.