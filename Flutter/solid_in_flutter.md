# 플러터에서 솔리드 원칙

SOLID 원칙은 소프트웨어 설계를 더 이해하기 쉽고 유연하며 유지보수하기 쉽게 만드는 것이 목표인 객체 지향 프로그래밍 가이드라인이다. 이러한 원칙을 플러터로 개발할 때 어떻게
적용하는지 살펴보겠다.

## 단일 책임 원칙 (SRP, single responsibility principle)

단일 책임 원칙에서는 클래스가 변경될 이유가 단 하나만 있어야 한다고 규정한다. 플러터에서 단일 책임 원칙을 적용한다는 말은 UI 위젯의 책임을 비즈니스 로직과 분리한다는
의미이다. 위젯은 데이터를 표시하고 사용자 상호작용을 처리해야 하지만 광범위한 비즈니스 로직이나 데이터를 가져오는 코드를 포함해서는 안된다. UI 위젯과 비즈니스 로직 클래스를
분리함으로써 각 구성 요소는 하나의 책임을 갖게 되며 UI 표현을 변경하더라도 데이터를 가져오거나 처리하는 로직에 영향을 미치지 않는다. 마찬가지로 데이터를 가져오는 로직을
변경해도 UI가 표시되는 방식에 영향을 미치지 않는다.

## 개방/폐쇄 원칙 (OCP, open/closed principle)

클래스는 확장에는 개방되고 수정에는 폐쇄되어야 한다. 즉 기본 클래스를 수정하지 않고도 자식 클래스에서 새로운 동작을 추가할 수 있어야 한다. 이러한 방식은 특히 외부에 배포하는
라이브러리나 유틸리티 라이브러리를 개발할 때 유용하다.

다음 코드를 살펴보자.

```dart
abstract class Shape {
  double area();
}

class Rectangle implements Shape {
  final double width;
  final double height;

  Rectangle(this.width, this.height);

  @override
  double area() {
    // <--
    return width * height; // <--
  } // <--
}

class Circle implements Shape {
  final double radius;

  Circle(this.radius);

  @override
  double area() {
    // <--
    return 3.14 * radius * radius; // <--
  } // <--
}

// 사용법
class AreaCalculator {
  double totalArea(List<Shape> shapes) {
    double area = 0;
    for (final shape in shapes) {
      // 각 모양을 몰라도 면적을 얻을 수 있음
      area += shape.area(); // <--
    }
    return area;
  }
}
```

## 리스코프 치환 원칙 (LSP, liskov substitution principle)

객체는 프로그램의 의도된 기능을 해치지 않으면서 하위 타입의 인스턴스로 대체할 수 있어야 한다. 플러터에서는 자식 클래스 위젯이 부모 클래스가 사용될 것으로 예상되는 모든 곳에서
사용될 수 있도록 해야 한다. 플러터의 StatelessWidget과 StatefulWidget은 리스코프 치환 원칙이 어떻게 적용되는지 보여주는 좋은 예이다. 개발자는 해당
위젯이 담당하는 UI의 특정 부분에 상태가 필요한지에 따라 애플리케이션의 전체 구조에 영항을 미치지 않고 이 두 가지 유형의 위젯 중 하나에서 다른 하나로 원활하게 전환할 수
있다.

## 인터페이스 분리 원칙 (ISP, interface segregation principle)

클라이언트는 사용하지 않는 인터페이스에 의존하도록 강요되어서는 안 된다. 플러터에서 이는 간결하면서도 한 가지에 집중하는 인터페이스 (또는 추상 클래스)를 설계하는 것을 의미한다.
예를 들어 위젯 상호작용을 위한 인터페이스가 있을 때 관련 없는 메서드를 하나로 묶는 것은 좋지 않다. 대신 TapHandler나 LongPressHandler와 같이 서로 다른
기능에 별도의 인터페이스를 생성하는 것이 좋다.

## 의존성 역전 원칙 (DIP, dependency inversion principle)

고수준 모듈은 저수준 모듈에 의존적이지 않아야 하며 둘 다 추상화에 의존해야 한다. 플러터에서 이 원칙은 의존성을 구조화해 재사용성과 테스트 가능성을 높이는 데 도움이 될 수
있다. 데이터 소스가 필요한 위젯이라면 구체적인 DatabaseDataSource보다는 추상적인 DataSource 인터페이스에 의존해야 한다. 이렇게 하면 테스트 시 데이터
소스를 다른 것으로 교체하거나 모의 데이터를 사용할 수 있다.

객체 지향 프로그래밍을 살펴보며 이미 많은 예시를 다루었으므로 여기서는 중복해서 설명하지 않는다.

SOLID 원칙을 적용하면 모듈식 위젯 개발을 돕고 재사용성이 높아지며 테스트가 쉬워진다. 설계 단계에서 더 많은 노력과 사전 계획이 필요할 수 있지만 궁극적으로 더 효율적이고
확장 가능한 개발 프로세스를 구축할 수 있다.