### EMC_36. 비동기성이 필수일 때에는 std::launch::async를 지정하라.
std::async를 호출해서 어떤 함수를 실행하는 것에는 그 함수를 비동기적으로 실행하겠다는 의도가 깔려있다. 하지만 항상 그런 의미를 갖는 것은 아니다. std::async호출은 함수를 어떤 시동 방침에 따라 실행한다는 좀 더 일반적인 의미를 갖는다.

함수 f를 std::async를 통해서 실행한다고 할때
- std::launch::async 시동 방침을 지정하면 f는 반드시 비동기적으로 다시 말해서 다른 스레드에서 실행
- std::launch::deferred 시동 방침을 지정하면 f는 std::async가 돌려준 미래 객체(std::future)에 대해 get 이나 wait가 호출될 때에만 실행될 수 있다. 다시 말해서, f는 그러한 호출이 일어날 때까지 지연된다(deferred). get이나 wait가 호출되면 f는 동기적으로 실행된다. 즉 f를 호출한 호출자는 f의 실행이 종료될 때까지 block된다. 그리고 다시 말하지만 get이나 wait가 호출되지 않으면 f는 결코 실행되지 않는다.

그런데 std::async의 기본 시동 방침은 저 둘을 OR로 결합한 것이다
``` cpp
auto fut1 = std::async(f); //함수 f를 기본 시동 방침으로 실행한다.

auto fut2= std::async(std::launch::async | std::launch::deferred, f); //함수 f를 비동기로 또는 지연해서 실행한다.
```
즉 기본적으로 std::async를 호출하면 f는 비동기적으로 실행될 수도 있고 동기적으로 실행될 수도 있다. std::async를 비롯한 표준 라이브러리의 스레드 관리 구성요소드르이 스레드의 생성과 파괴, 과다구독 회피, 부하 균형화의 책임을 떠맡을 수 있는 것은 이러한 유연성 덕분이다.(때에따라서 비동기로 바로 실행하기도 하고, 지연시켜서 실행하기도하고...)

``` cpp
//다음 문장은 스레드 t에서 실행된다고 가정
auto fut = std::async(f); // 기본 시동 방침으로 f를 실행한다.
```

- f가 지연 실행될 수도 있으므로, f가 t와 동시에 실행될지 예측하는 것이 불가능하다
- f가 fut에 대해 get이나 wait를 호출하는 스레드와는 다른 스레드에서 실행될 지 예측하는 것이 불가능하다. t에서 fut에 대한 get이나 wait를 호출해도 f가 t와는 다른 스레드에서 실행될지는 예측할 수 없다.
- 모든 프로그램의 경로에서 fut에 대한 get이나 wait 호출이 일어난다는 보장이 없으므로 f가 반드시 실행될 것인지 예측하는 것이 불가능할 수 있다.

### TLS와의 호흡이 잘 맞지 않을 수 있다.
만약 f에 스레드 지역 저장소(thread-local storage : TLS)를 읽거나 쓰는 코드가 있다고 할 때, 그 코드가 어떤 스레드의 지역 변수에 접근할지 예측할 수 없기 때문에, TLS와는 기본시동 방침의 스케쥴링 유연성이 잘 맞지 않을 수 있다.
``` cpp
auto fut = std::async(f); // f의 TLS가 독립적인 스레드의 것일 수도 있고, fut에 대해 get이나 wait를 호출하는 스레드의 것일 수도 있다.
```
또한 만료 시간이 있는 wait 기반 루프에도 영향을 미친다. wait_for 나 wait_until을 호출하면 std::future_status::deferred라는 값이 반환되기 때문이다. 

``` cpp
using namespace std::literals; //c++14의 시간 접미사들

void f() //1초간 수면후 반환
{
    std::this_thread::sleep_for(1s);
}

auto fut = std::async(f); //f를 비동기적(기본 동작 방침)으로 실행

//f의 실행이 끝날 때까지 루프를 반복한다. 그런데 실행이 끝나지 않을 수도 있다.
while(fut.wait_for(100ms) != std::future_status::ready)
{
    ...
}
```
f가 지연이 된다면 fut.wait_for는 항상 std::future_status::deferred를 돌려주므로 std::future_status::ready와 절대 같지 않게되어 루프는 종료되지 않는다. 즉 지연이 될 경우가 문제가 되는 것인데 이는 아주 많은 부하가 걸리지 않는 상황에서는 발견될 가능성이 적은 버그이다. 이문제의 해결책은 std::async호출이 돌려준 미래 객체를 이용해서 해당 과제가 지연되었는지 점검하고, 지연되었다면 시간 만료기반 루프에 진입하지 않게 하는 것이다.
그런데 안타깝게도 과제의 지연 여부를 미래 객체로부터 직접 알아내는 방법은 없다. 이때 대신 wait_for 같은 시간 만료 기반 함수를 호출한다. 그리고 실제로 무언가를 기다리는 것이 아니고 반환값이 std::future_status::deferred인지만 보면되므로 만료 시간을 0으로 해서 wait_for를 호출하는 것이다.

``` cpp
auto fut = std::async(f);

if(fut.wait_for(0s) == std::future_status::deferred) //만일 과제가 지연되었으면
{
    //... fut에 wait나 get을 적용해서 f를 동기적으로 호출한다.
} else { //과제가 지연되지 않았다면
    while(fut.wait_for(100ms) != std::future_status::ready) { //무한 루프는 불가능하므로(f가 완료되었다고 가정)
    {
         ... //과제가 지연되지도 않았고 준비되지도 않았으므로 준비될 때까지 동시적 작업을 수행한다.
    }
    ... //fut이 준비되었다
}
```

따라서 이러한 여러 사항들을 고려할떄 기본 시동 방침과 함꼐 std::async를 사용하는 것은 다음 조건들이 모두 성립할 때에만 적합하다는 것이다
- 과제가 get이나 wait를 호출하는 스레드와 반드시 동시적으로 실행되어야 하는 것은 아니다
- 여러 스레드 중 어떤 스레드의 thread_local 변수들을 읽고 쓰는지가 중요하지 않다.
- std::async가 돌려준 미래 객체에 대해 get이나 wait가 반드시 호출된다는 보장이 있거나, 과제가 전혀 실행되지 않아도 괜찮다.
- 과제가 지연사태일 수도 있다는 점이 wait_for 이나 wait_until을 사용하는 코드에 반영되어 있다.

이 조건 중 하나라도 성립하지 않는다면 std::async가 주어진 과제를 진정으로 비동기적으로 실행하도록 강제할 필요가 있다. 그렇게 하는 방법은 std::launch::async를 첫 인수로 지정해서 std::async를 호출하면 된다.

``` cpp
auto fut = std::async(std::launch::async, f); //f를 비동기적으로 시동한다
```
하지만 위처럼 항상 std::launch::async 인수를 지정하기 귀찮으면 template를 써서 활용할 수 있다
``` cpp
//c++11 버전
template<typename F, typename... Ts>
inline
std::future<typename std::resultof<F(Ts...)>::type>
reallyAsync(F&& f, T&&... pparams) // 비동기적 f(params...) 호출을 위한 미래 객체를 돌려준다.
{
    return std::async(std::launch::async, std::forward<F>(f), std::forward<Ts>(params)...);
}

//c++14 버전
template<typename F, typename... Ts>
inline
auto
reallyAsync(F&& f, T&&... pparams) // 비동기적 f(params...) 호출을 위한 미래 객체를 돌려준다.
{
    return std::async(std::launch::async, std::forward<F>(f), std::forward<Ts>(params)...);
}
```
호출가능한 객체 f와 0개 이상의 매개변수들로 이루어진 매개변수 묶음 params를 받아서 그것들을 std::async에 완벽하게 전달한다.
그리고 std::futre 객체를 돌려준다.

### 정리
- std::async의 기본 시동 방침은 과제의 비동기적 실행과 동기적 실행을 모두 허용한다.
- 그러나 이 유연성 때문에 thread_local 접근의 불확실성이 발생하고, 과제가 절대로 실행되지 않을 수도 있고, 시간 만료 기반 wait 호출에 대한 프로그램 논리에도 영향이 미친다.
- 과제를 반드시 비동기적으로 실행해야 한다면 std::launch::async를 지정하라