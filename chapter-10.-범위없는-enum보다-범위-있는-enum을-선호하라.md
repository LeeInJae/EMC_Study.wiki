``` cpp
enum Color { black, white, red}; //black, white, red는 Color가 속한 범위에 속함
auto white = false; //오류! 이 범위에 이미 white가 선언되어 있음.
```

사실 위와 같이 정의하면 enum의 범위 바깥으로 black, white, red가 벗어난다.(공식적으로 허용하는 것이며 이를 범위 없는 enum이라고 부른다)
이애 대응되는 새로운 C++11의 새로운 열거형인 범위있는 enum에서는 그러한 누수가 일어나지 않는다.

``` cpp
enum class Color {black, white, red}; //black, white, red는 Color 범위에 속함(위와의 차이점은 Color가 속한 범위에 속하는 것이 아닌것)
auto white = false; //OK
Color c = white; //오류. Color 값으로 받을만한 white가 존재하지 않음
Color c= Color::white; //OK.
auto c = Color::white;
```

### namespace에 대한 오염을 줄이는 것만으로도 enum보다 선호할 이유가 충분히 크다.

범위없는 enum의 열거자들은 암묵적으로 정수 형식으로 반환된다.

``` cpp
enum Color { black, white, red };
double a = Color::black;
int b = Color:: white;
short int c = Color:: red;


```

그러나 다음과 같이 enum class 라면 암묵적인 변환을 허용하지 않는다.     
만약 정수타입으로 변환을 하고 싶다면 casting을 사용하면 된다.

``` cpp
       enum class Color { black, white, red };
       double a = black;
       int b = white;
       short int c = red;
     
       short int c = static_cast<short int>(Color::red); //이녀석은 캐스팅을 시켰으므로 컴파일 가능
```

### 전방 선언이 가능하다

전방 선언을 통해 해당 컴파일 시간을 줄일 수 있다.
``` cpp
enum class Color; //전방 선언 불가
enum Color //전방 선언 불가
```

그런데 C++11에라면 enum 으로도 전방 선언이 가능하다 왜일까?
먼저 enum에서 바탕 형식 이라는 것을 살펴보자. 바탕 형식이라는 것은 enum이 해당 값을 표현하기 위해 갖는 타입을 말한다.

``` cpp
enum Status
{
     GOOD = 0,
     FAILED = 1,
     INCOMPLETE = 100,
     CORRUPT = 200,
     INDETERMINATE = 0xFFFFFFFF
};

//이녀석 같은 경우에는 가장 큰 타입이 0xFFFFFFFF이므로 32bit가 필요하다. 
```

그런데 여기서 주목할점이, c++98에서 enum이 전방선언 될 수 없는 이유가 이것이다. enum Status;라고 전방선언을 하기위해서 컴파일러는 이 Status가 가지는 타입을 지정해야하는데 안에 내용물을 알 수 없으니 그 타입을 지정할 수 없게 된 것이다. 그래서 컴파일러는 에러를 내뱉는다. 
그리고 전방선언을 할 수 없다면, 해당 enum값이 바뀌면 그 enum 값을 쓰는 모든 곳에서 재컴파일이 일어나므로 컴파일 시간은 길어질 수 밖에 없다(이건 진짜 겪어본 사람만이 안다)
이를 방지하고자 enum calss 는 기본적인 바탕 형식이 int형식이다. 물론 바탕형식을 사용자가 지정할 수 있다.

``` cpp
       enum class Phone : char
       {
              IPHONE,
              SAMSUNG,
              G5,
       };
```

그런데 c++11 에서는 enum 도 바탕형식을 지정할 수 있고, 바탕형식이 지정되면 해당 enum을 표현하기 위한 타입을 컴파일러가 컴파일 시간에 알 수 있기 때문에 전반 선언이 가능해진다.

``` cpp
       enum Portal : std::uint8_t //전방 선언 가능해짐
       {
              naver,
              daum,
              hanmir,
       };
```

그러면 정작 enum class 만을 써야하는걸까?
enum이 더 유용한 경우도 있다.
정리부터하면 , 암묵적 변환이허용이 안되어서 항상 캐스팅을 해주어야만 하는 경우가 대표적인 예이다.

``` cpp
//사용자 정보를 저장하는 타입
using UserInfo = std::tuple<std::string, //사용자 이름
                            std::string, //email
                            std::size_t>; //평판

UserInfo uInfo;
enum Fields { uiName, uiEmail, uiReputation };
enum class CFields { name, email, reputation };

// 암묵적인 정수타입으로 변환이 되어서 이렇게 갖고오는 것이 가능하다.
auto val1 = std::get<uiEmail>(uInfo);

// 암묵적인 변환이 허용되지 않으므로 명시적인 타입 캐스팅이 필요하다.
auto val2 = std::get<static_cast<std::size_t>(cFields::email)>(uInfo);
```
이를 해결하기 위해서는 constexpr 함수 템플릿을 활용하여 일반화 함수를 만들면 해결은 가능하다(뒤에 해당 개념들을 배우고 다시 설명)


### 결론
- enum vs enum class 는 압도적으로 enum class의 장점이 많지만, 암묵적인 변환에 관한점에서는 장점이 될수도 단점이 될 수도 있다. 따라서 상황에 맞게 쓰는것이 좋을 것 같다...
( enum은 참고로 2400baud 모뎀이 최신 모뎀으로 각광받던 시절에 나온 것이라고 함, enum class를 쓰라고 책에서는 주장!)








