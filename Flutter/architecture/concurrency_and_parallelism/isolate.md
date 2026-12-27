# 아이솔레이트로 범위 확장하기

다트의 isolate는 독립적인 작업자로 스레드와 유사하지만 메모리를 공유하지 않으며 메인 애플리케이션 스레드와 병렬로 실행된다. 각 isolate에는 자체 메모리 영역
_heap_ 이 있으며 메모리 상태가 공유되지 않도록 보장해 더 예측 가능하고 안전한 코드를 작성하게 한다.

플러터 개발에서 최적의 성능과 원활한 사용자 경험을 달성하려면 특히 CPU 집약적인 작업을 효율적으로 관리해야 한다. 여기에 다트의 isolate 개념과 플러터의 compute
함수가 매우 유용하다.

먼저 동기 버전의 JSON 파싱 함수를 살펴보면 메인 스레드에서 실행되며 JSON 문자열이 크면 UI를 잠재적으로 차단할 수 있다.
```dart
Future<void> loadJsonDataSynchronously() async {
  setState(() => isLoading = true;);

  final jsonString = await loadJsonString();
  final parsedJson = parseJson(jsonString); // <--
  
}
```