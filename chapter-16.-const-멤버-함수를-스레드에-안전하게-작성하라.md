
``` cpp
class Polynomial 
{
  public:
  using RootsType = std::vector<double>; 
  RootsType roots() const; //근을 구하는 함수이다.
  …
};
```
위와같은 클래스가 있다고 해보자. 
근을 구하는 식은 연산이 많이 필요하다. 따라서 근을 무분별하게 계속 구하기 보다는 꼭 구해야 할때만 계산하는 것이 좋다.
예를 들면 캐시기능을 넣으므로써, 이미 구한 근이 있다면 그 근을 저장해놓았다가 리턴해주면 된다.

``` cpp

class Polynomial 
{
  public:
  using RootsType = std::vector<double>; 
  RootsType roots() const; // 근을 구하는 함수.
  …

class Polynomial {
public:using RootsType = std::vector<double>;

RootsType roots() const
{
  // 계산되지 않은 것이라면, 계산해서 근을 구한다.
  if (!rootsAreValid) 
  { 
    // 근을 구한다. 여기 연산은 꽤나 성능에 영향을 많이 미친다.(오래 걸림)
    ... 

    rootsAreValid = true; //근을 구했다고 체크해놓음.
  }
  return rootVals;
}

private: 
  mutable bool rootsAreValid{ false }; 
  mutable RootsType rootVals{}; 

};
```

개념적으로 근을 구하는 것이 객체자체의 값을 바꾸는 것은 아니므로 const로 선언했다. 그런데 const 함수내에서도 rootsAreValid와 RootVals는 바뀌어야 할 때가 있다. (캐싱을 위해서) 따라서 해당 멤버 변수들을 mutable로 선언하였다. (캐싱이 유효하다면 캐싱값을 돌려주고, 캐싱이 유효하지 않다면 계산을 다시 해야하기 때문이다)

그런데 위의 객체에 대해서 두개의 스레드에서 동시에 호출한다고 생각해보자.

#### 스레드1
auto rootsOfP = p.roots();

#### 스레드2
auto valsGivingZero = p.roots();

roots는 const 는 멤버 함수이다. 이는 읽기 연산만을 한다는 것을 뜻하고, 여러 스레드가 동기화 없이 읽기 연산을 수행하는 것은 보통 안전하다.
적어도 개념적으로는 그렇다. 그러나 지금 예에서는 안전하지 않다.
roots 안에서 두 스레드 중 하나 혹은 둘다 자료 멤버 rootsAreValid와 rootVals를 수정하려 들 수 있기 때문이다. 즉 서로 다른 스레드들이 같은 메모리를 동기화 없이 읽고 쓰려 할 수 있으며,
그러한 상황은 data race(자료 경쟁)의 정의와 일치한다. 결과적으로 이 코드는 미정의 행동을 유발 할 수 있다.

근본적인 문제는 roots가 const로 선언되어 있지만 스레드에 안전하지는 않다는 점이다. 따라서 이제부터는 스레드에서의 안정성을 잡아야 한다.
이를 해결하는 가장 쉬운 방법은 통상적인 동기화 수단, 즉 뮤텍스를 사용하는 것이다. (std::mutex)

``` cpp
class Polynomial
{
public:
       using RootsType = std::vector<double>;
       RootsType roots() const
       {
              std::lock_guard<std::mutex> g(m); //lock을 건다
              //roots를 구하지 않은 경우에 계산을 하도록 한다(cache가 valid한지 체크한다)
              if (!rootsAreValid)
              {
                      ...  //계산하고, cache에 대한 valid를 체크한다.
                             rootsAreValid = true;
              }
              return rootVals;
       }
private:
       mutable std::mutex m;
       mutable bool rootAreValid{ false };
       mutable RootsType rootVals{};
};
```

위와 같이 lock을 이용하면 스레드에서의 안정성을 잡을 수 있다. 하지만 문제는 존재한다. std::mutex는 복사가 불가능 하다. (move only type) 따라서 이동만이 가능하며 이 얘기는 해당 클래스를 복사할 수 없다는 것이다. 오직 이동만(move) 가능하다.

#### std::atmoic

그런데 std::mutex를 사용하면 성능에서 문제가 될 수 있다. 스레드의 상태 변환을 살펴보면 좋을 것 같다(컨텍스트 스위칭, 스레드의 상태). 따라서 간단하게 특정 멤버 함수가 몇번이나 호출되었는지 체크하고싶은 기능들은 std::mutex를 안쓰고 std::atmoic을 이용하는 것이 좋다.(각 연산이 개별적으로 수행됨이 보장)

```cpp
class Point
{
public:
       double distanceFromOrigin() const noexcept
       {
              ++callCount;
              return std::sqrt((x * x) + (y * y));
       };
private:
       mutable std::atomic<unsigned> callCount{ 0 };
       double x, y;
};
```
std::atomic 또한 원자성을 보장하며 copy가 불가능하고 move만 가능하다.
이렇듯 std::atmoic 을 이용하여 처리할 수 있으면 mutex를 쓰는것보다 성능상에서 이점을 볼 수 있다.
하지만 주의해서 사용해야하는 경우가 있다. 다음의 경우를 보자.

``` cpp
class Widget
{
public:
       int magicValue() const
       {
              if (caheValid) return cahedValue;
              else
              {
                      auto val1 = expensiveComputation1();
                      auto val2 = expensiveComputation2();
                      cachedValue = val1 + val2;
                      cacheValid = true;
                      return cachedValue;
              }
       }
private:
       mutable std::atomic<bool> cacheValid{ false };
       mutable std::atomic<int>  cachedValue;
};
```

위처럼 클래스를 작성했다고 생각해보자. 의도한 바는 무엇인가하면 std::mutex를 쓰지 않고, std::atomic 을 사용함으로써 성능을 향상시키려고자 한 것이다.
하지만 위의 코드는 상당한 문제점을 가지고 있을 수 있다.

- 한 스레드가 Widget::magicValue를 호출. cacheValid가 false라고 관측하고, 비용이 큰 두 계산을 수행한후 둘의 합을 cachedValue에 배정한다.
- 그 시점에서 둘째 스레드가 Widget::magicValue를 호출하는데, 역시 cacheValid가 false라고 관측해서 첫 스레드가 방금 한것과 동일한 비싼 계산들을 수행한다.( 이 둘째 스레드가 여러개 스레드가 될 수 있다)

여기서의 문제는 cachedValue는 계산되었지만 cacheValid가 갱신이 되어있지 않아서 생길 수 있는 문제이다.

그렇다면 cachedValue와 cacheValid 의 순서를 바꾸면 해결이 될까?

``` cpp
class Widget
{
       int magicValue() const
       {
              if (caheValid) return cahedValue;
              else
              {
                      auto val1 = expensiveComputation1();
                      auto val2 = expensiveComputation2();
                      cacheValid = true;
                      cachedValue = val1 + val2;
                      return cachedValue;
              }
       }
};
```

- cacheValid가 false라고 해보자.
- 한 스레드가 Widget::magicValue를 호출해서, cacheValid가 true로 설정되는 지점까지 나아간다.
- 그 시점에서 둘쨰 스레드가 Widget::magicValue를 호출해서 cacheValid를 점검한다. 그것이 true임을 관측한 둘쨰 스레드는 첫 스레드가 cachedValue에 값을 배정하기 전에 cachedValue를 돌려준다. 따라서 그 반환값은 정확하지 않다.

따라서 오히려 이상한값을 전달받게되어 더 큰 문제를 야기할 수 도 있다.
이상의 내용을 통해서 동기화가 필요한 변수 하나 또는 메모리 장소 하나에 대해서는 std::atmoic을 사용하는 것이 적합하지만, 둘 이상의 변수나 메모리 장소를 하나의 단위로서 조작해야 할 떄에는 뮤텍스를 꺼내는 것이 바람직하다.

mutex를 통해 한 단위(디비에서의 트랜잭션이라고 볼 수도 있겠다)로서 조작해야할때에는 뮤텍스가 바람직하다는 것.

#### 정리

스레드의 안정성에 대해서 논의를 해보자면, 멀티스레드로 동작하지 않을 것이 확실하면 스레드 안정성을 고려하지 않아도 된다. 하지만 그렇지 않다면 반드시 스레드 안정성에 대해서 고려를 해야한다. 따라서 const 멤버 함수가 언제라도 동시적 실행 상황에 처할 것이라고 가정하는 것이 안전하며, 항상 스레드에 안전하게 ㅏㅁㄴ드는 것이 바람직하다.






