# cppPractice
 
언리얼 엔진의 구조(Engine, World, Actor)를 C++로 직접 흉내 내 보면서 만든 콘솔 게임 엔진 실습입니다.
텍스트 파일로 된 맵을 읽어 액터를 배치하고, 키보드로 플레이어를 움직입니다.
 
## 실행 화면
 
```
**********
*P       *
*        *
*        *
*        *
*        *
*    M   *
*        *
*       G*
**********
```
 
| 기호 | 액터 |
| --- | --- |
| `*` | 벽 (`AWall`) |
| `P` | 플레이어 (`APlayer`) |
| `M` | 몬스터 (`AMonster`) |
| `G` | 골 (`AGoal`) |
 
`W` `A` `S` `D`로 이동하고, 벽에는 막힙니다.
 
## 구조
 
언리얼의 이름 규칙(클래스 접두어 `F`, `U`, `A`, `T`)과 구조를 따라 만들었습니다.
 
```
FEngine (싱글톤, GEngine 매크로로 접근)
 └── UWorld
      └── AActor 목록
           ├── APlayer
           ├── AWall
           ├── AMonster
           ├── AGoal
           └── AFloor
```
 
### FEngine
- 싱글톤으로 만들고 언리얼처럼 `GEngine` 매크로로 어디서든 접근
- `Init` → `Run` → `Term` 순서로 실행
- `Run`은 **Input → Tick → Render**를 반복하는 게임 루프
- `Init`에서 `Level01.map` 파일을 한 줄씩 읽고 기호에 맞는 액터를 생성해 World에 등록
 
### UWorld
- 액터 목록을 가지고 있고 매 프레임 모든 액터의 `Tick`, `Render`를 호출
- `SpawnActor`로 액터 추가
- `SortActor`로 ZOrder 순 정렬. 바닥이 먼저 그려지고 플레이어가 가장 위에 그려짐
 
### AActor
- 모든 게임 오브젝트의 부모 클래스
- 위치(`FVector2D`), 모양(문자), ZOrder, 충돌 여부를 가짐
- `Tick`, `Render`, `ActorBeginOverlap`, `Hit`을 가상 함수로 두고 자식 클래스가 필요한 것만 override
- 콘솔 커서를 액터 위치로 옮겨서 해당 칸만 그림
 
### APlayer
- 입력받은 키로 위치를 옮긴 뒤 다른 액터와 충돌하면 원래 위치로 되돌림
 
### 그 외
- `FVector2D`: 복사 생성자와 `+`, `-`, `==`, `=` 연산자 오버로딩
- `TDynamicArray`: `std::vector`처럼 공간이 부족하면 용량을 두 배로 늘리는 템플릿 동적 배열과 깊은 복사
 
## 실습 순서
 
커밋 기록을 보면 아래 순서로 진행했습니다.
 
1. 클래스 설계, World 클래스
2. 상속과 가상 함수(virtual / override), 슬라임·고블린·멧돼지 몬스터 예제
3. 다운캐스팅, 소멸자
4. 파일에서 맵 읽기, ZOrder
5. 템플릿으로 동적 배열과 Iterator 구현
6. 위 내용을 모아 Engine / World / Actor 구조로 정리
 
## 개발 환경
 
| 항목 | 내용 |
| --- | --- |
| 언어 | C++ |
| IDE | Visual Studio 2022 |
| 플랫폼 | Windows 콘솔 (`conio.h`, `Windows.h` 사용) |
 
## 실행 방법
 
1. `cppPractice.vcxproj`를 Visual Studio로 열기
2. `Level01.map`이 실행 위치(프로젝트 폴더)에 있는지 확인
3. `Ctrl + F5`로 빌드 후 실행
 
