### 정의
std::make_unuique와 std::make_shared는 각각 smart pointer(shared_ptr, unique_ptr)를 만들기 위한 템플릿 함수이다.
std::make_shared는 C++ 11에 포함되어있지만 std::make_unique는 c++14에서 포함되었다.
그런데, 이렇게 C++11에서도 std::make_unique와 비슷하게 만들수 있다.
코드를 보면 3가지 동작으로 나뉠 수 있다.

- 자신의 매개변수들을 생성할 객체의 생성자로 완벽전달
- new가 돌려준 raw pointer를 사용하여 std::unique_ptr 생성
- 생성한 std::unique_ptr return

``` cpp
template<typename T, typename... Ts>
std::unique_ptr<T> make_unique(Ts&&... params)
{
       return std::unique_ptr<T>(new T(std::forward<Ts>(params)...));
}
```

std::make_unique와 std::make_shared도 작동하는 방식은 똑같다.
- 임의의 개수와 형식의 인수들을 받는다
- 그것들을 생성자로 완벽 전달해서 객체를 동적으로 생성한다.
- 그 객체를 가리키는 똑똑한 포인터를 반환한다.

이런 작동방식을 하는 것에는 하나가 더 있는데 , std::allocate_shared 이다.(이 함수는 첫번쨰 인자가 동적 메모리 할당에 쓰일 할당자 객체라는 점이 다르다, allocation을 직접 지정)

### 장점 1 . 명시적인 코드

``` cpp
auto upw1(std::make_unique<Widget>()); //make 함수를 사용
std::unique_ptr<Widget> upw2(new Widget); //make 사용하지 않음
auto spw1(std::make_shared<Widget>()); //make 함수를 사용
std::shared_ptr<Widget> spw2(new Widget); //make 사용하지 않음
```
일단 코드를 비교해보면 Widget이라는 타입의 객체를 shared_ptr로 관리하기 위해서는 비 make함수를 활용한다면 Widget 타입이 2번이나 등장하게 된다.
- typing 양이 증가하게 된다.
- 컴파일 시간이 늘어나게 된다.
- 목적 코드의 덩치가 커진다.
- 중복된 코드로 인해 버그로 이어질 경우가 있다.

### 장점2. 예외에 안정적이다.
``` cpp
void processWidget(std::shared_ptr<Widget> spw, int priority);
```
다음과 같이 std::shared_ptr를 값으로 전달받는 함수가 있다고 해보자.(이 함수는 chapter 41을 공부하면 합당하다는 것을 알 수 있다, 추후에 정리)
``` cpp
processWidget(std::shared_ptr<Widget>(new Widget), computePriority()); //자원 누수 위험이 있다.
```
그리고 이 함수를 다음과 같이 호출으 한다고 해보자.
이 함수가 왜 자원 누수의 위험이 있는지는 컴파일러의 작동 방식을 알면 이해할 수 있다.

이 함수가 호출되는 과정은 이렇다.
함수를 실행시키기전에 함수의 인수들이 먼저 컴파일러에 의해 평가가되는데, 그 과정을 조금더 자세히 보자.

- 표현식 "new Widget"이 평가된다. 즉 Widget이 힙에 생성 됨
- new가 산출한 포인터를 관리하는 std::shared_ptr<Widget>의 생성자가 실행된다.
- computerPriority가 실행된다.

이러한 일을 컴파일러가 한다. 하지만!!!! 순서대로 실행되지 않는다.
std::shared_ptr의 생성자가 호출되기전에 new Widget이 먼저 실행되는것은 확실하다 그러나 computerPriority의 실행 순서는 알수가 없다. 그 이전일지, 중간일지, 그 이후일지 알수가 없는 것이다.
이러한 경우로 함수가 실행될 수 있다.

- "new Widget" 실행
- computerPriority 실행  //중간단계에서 실행
- std::shared_ptr 생성자를 실행

왜냐하면 std::shared를 통해서 객체가 관리되기 전에 computerPriority 안에서 예외가 던져져서 std::shared_ptr로 관리할 수 없게되면, 메모리 누수의 가능성이 있는 것이다.

그런데 make_shared 를 활용하면 이러한 위험성을 없앨 수 있다.
``` cpp
processWidget(std::make_shared<Widget>(), computePriority());
```

make_shared는 이러한 객체생성과 shared_ptr로의 할당을 하나의 묶음(db에서의 transaction 처럼) 으로 수행하게 된다.
즉 ,std::make_shared가 먼저 호출이된다면 computerPriority 안에서 예외가 발생된다고 하더라도 이미 shared_ptr의 관리를 받게 되므로 안전하게 메모리 해제가 된다.
std::make_shared가 나중에 호출이 된다면 computerPriority안에서 예외가 일어나도 아예 Widget 객체가 동적할당이 되지 않은 상황이므로 자원 누수에 대해서는 걱정하지 않아도 된다.
이는 역시 std::make_unique 에서도 정확하게 마찬가지로 동작한다.

### 장점 3. 좀 더 효율적이다.
``` cpp
std::shared_ptr<Widget> spw(new Widget);
```
이 코드를 보자. 이는 실행시키는 코드는 한줄 이지만 안에서 내부적으로는 메모리 할당이 2번 일어나게된다.
- Widget 객체 생성 
- Widget 객체를 관리하기 위한 shared_ptr의 control block의 메모리 할당


``` cpp
auto spw = std::make_shared<Widget>();
```
다음과 같이 이 코드를 보자. 이는 메모리 할당이 단 한번만 일어난다.
- shared_ptr의 control block과 Widget객체를 모두 담을 수 있는 메모리가 한번에 할당이 된다.

실제로 이는 성능을 향상 시킨다. 프로그램의 정적 크기가 줄어들며, 실행 시점에서 메모리를 한 번만 할당하기 때문이다.
또한 mkae_shared를 사용하면 내부적으로 관리하는 데이터가 실제로 줄어들어서 전체적인 메모리 사용량 또한 줄어들게 된다.

하지만 이러한 장점이 있더라도, 선호하라는 것이지 항상 사용하라는 것은 아니다.

### 사용하지 않아야하는 경우 1. 커스텀 삭제자가 필요한 경우

make_shared는 custom deleter를 지정할 수 없다.

``` cpp
auto widgetDeleter = [](Widget* pw) {...};
std::unique_ptr<Widget, decltype(widgetDeleter)>
upw(new Widget, widgetDeleter);
std::shared_ptr<Widget> spw(new Widget, widgetDeleter);

``` 
chapter 18, 19에서 설명했지만 커스텀 삭제ㅏㅈ를 지정할 수 있음에도 불구하고 ,make 함수를 활용하면 이를 지정할 수 없다.

### 사용하지 않아야하는 경우 2. () 와std::initializer_list를 받는 생성자가 모두 존재하는 경우
- make 함수들은 자신의 매개변수들을 객체의 생성자에 완벽하게 전달한다.


``` cpp
auto upv = std::make_unique<std::vector<int>>(10, 20);
auto spv = std::make_shared(std::vector<int>>(10, 20);
```
다음을 보자.
값이 20인 요소 열개를 담은 std::vector ?
10, 20인 요소를 담은 std::vector?

두 호출 모두 값이 20인 요소 10개짜리 std::vector를 생성한다. 이는 make 함수들이 내부적으로 매개변수들을 완벽 전달할 때 중괄호가 아니라 괄호를 사용함을 뜻한다.
그런데 피지칭 객체를 중괄호 초기치로 생성하려면 반드시 new를 직접 사용해야 한다. make함수로 그것을 해내려면 중괄호 초기치를 완벽하게 전달할 수 있어야 하는데 항목 30에서 설명하듯이 그것은 불가능하다.(우회책은 있음)

``` cpp
auto initList = { 10, 20 };
auto spv = std::make_shared<std::vector<int>>(initList);
```
다음과 같이 auto 형식을 연역하여 중괄호 초기치로부터 std::initializer_list객체를 생성하고 그것을 make함수에 넘겨주는 형식이다.

위의 2가지는 make_unique에도 완벽하게 적용?되는 한계들이다.

### make_shared 한계1. operator new와 operator delete를 오버로딩하는 경우
- 보통 new와 delete를 오버로딩 하면 딱 필요한 메모리 조각만큼만 할당하는 겨욱아 많다. 그런데 이런 루틴들은 커스터 할당과 커스텀 해제에는 잘 맞지 않는다. 왜냐하면 control  block 만큼의 크기를 더해서 메모리에 할당해야 하기 때문이다. 따라서 make 함수로써 new와 delete가 overloading된 클래스를 관리하는 것은 바람직하지 않다.

### make_shared 한계2. 메모리 낭비가 될 수 있다.
maked_shared를 활욯아면 객체 + shared_ptr에서 필요한 메모리 까지 한번에 할당한다고 했다. 이는 장점이자 단점이 될 수 있다.
- shared_ptr의 객체 참조 횟수(strong reference count)가 0이 되면 객체가 파괴된다(객체의 소멸자 호출) , 해당 메모리 영역이 해제가 되는 것은 아니다. 객체만 날리는 것이다.
- 객체가 차지하고 있던 메모리를 해제가되는 시점은 control block이 파괴될 때이다. (객체와 control block이 동적으로 할당된 같은 메모리 조각에 들어있기 때문이다)
- shared_ptr은 그것을 참조하는 마지막 std::shared_ptr과 std::weak_ptr  둘다 파괴된 후에만 해제됨.

실제로 control block을 참조하는 std::weak_ptr이 존재하면 control block은 계속해서 존재해야 한다(weak_ptr을 통해서 해당 메모리가 만료되었는지 아닌지 체크해야 하기 때문이다)
그리고 객체가 실제로는 참조횟수가 0이어서 소멸자가 호출이 되어서 사용할 수 없어서 소멸자는 호출되었더라도 ,그 메모리 영역은 사용할 수 없는 메모리 영역인 것이다(해제가 안되었기때문에)
따라서 최악의 경우 shared_ptr과 std::weak_ptr의 파괴 사이에 시간 간격이 꽤 길다면 이는 메모리 낭비를 불어일으키가 된다.

``` cpp
// 아주 큰 객체를 std::make_shared를 통해서 생성
class ReallyBigType { ... };
auto pBigObj =
std::make_shared<ReallyBigType>();
//std::shared_ptr들과 std::weak_ptr들을 생성해서 사용
...
//여기서 마지막 std::shared_ptr이 파괴되지만 std::weak_ptr은 여전히 남아 있음.
...
//여기서는 이미 객체는 파괴되었지만 객체가 차지하던 메모리는 할당되어 있는 상태
...
//마지막 weak_ptr이 파괴된다. control block 과 객체가 차지하던 메모리가 해제된다.
```
new를 사용하여 shared_ptr을 생성하면, 객체가 소멸되는 순간 객체가 차지하던 메모리만 소멸시킬 수 있어서 저런 한계점을 겪지않는다.


### make_shared에서 custom delete를 쓰고 싶을떄.
``` cpp
void processWidget(std::shared_ptr<Widget> spw, int priority);
void cusDel(Wkidget* ptr); //커스텀 삭제자

//이전처럼 자원 누수의 위험이 있음)
processWidget(
       std::shared_ptr<Widget>(new Widget, cusDel),
       computePriority());
//정확하지만 최적은 아님(자원 누수의 위험은 없음)
//미리 shared_ptr를 생성해서 shared_ptr을 인자로 넘겨줌
std::shared_ptr<Widget> spw(new Widget, customDel);
processWidget(spw, computePriority());
```

그런데 위의 두 함수에서 인자를 보면 예외에 안전하지 않는경우 new Widget을 통해 오른값을 넘겨준다. processWidget이 값으로 Widget을 받으므로, 오른값을 인자로 주면 이동 생성에 의해 만들어진다.

그런데 밑의 예외에 안전한 함수를 보면 spw라는 왼값을 인자로 주고 있다. 그렇다면 값에의한 생성이기 떄문에 복사생성자를 통해서 shared_ptr을 생성한다. 복사가 일어나면 내부적으로 참조 횟수를 원자적으로 증가시켜야 해서 성능상의 문제가 생길 수 있다. 따라서 이러한 경우 move를 사용하여 이동 생성이 일어나게 하는 것이 좋다.

``` cpp
processWidget(std::move(spw), computePriority());
```

물론, make 함수를 사용할 수 없는 상황을 그리 자지 만나지는 않는다. 따라서 make 함수를 쓸 수 있어면 사용하는 것이 옳은 선택이다.







