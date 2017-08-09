C++11 에서는 객체 생성시 구문이 아주 다양해졌다.
장점 : 선택의 폭이 넓어졌다
단점 : 굳이 왜이렇게 많나 싶을 정도로 혼란을 야기할 수 있다.

``` cpp
int x(0); //초기치를 괄호로 감싼 예
int y = 0; //초기치를 "=" 다음에 지정한 예
int z { 0 }; //초기치를 중괄호로 감싼 예
int a = {0}; //"="와 중괄호로 초기치를 지정한 예( 대부분의 c++ 컴파일러에서는 =와 중괄호가 같이 있다면 중괄호 초기치로 인식
```

그런데 초기화 구문을 보고 assignment(배정)가 일어난다고 오해하는 경우가 많다(실제로는 배정이 일어나지 않는다)
int 같은 primitive type(내장 형식)에서는 초기화와 배정이 그냥 학술적인 차원에서만 차이가 나지만, 사용자 정의 형식에서는 다른 함수들을 호출을 한다.

``` cpp
Widget w1; //기본 생성자를 호출
Widget w2 = w1; //복사 생성자를 호출(assignment 아님)
w1 = w2; //배정; 복사 배정 연산자(operator= )를 호출
```

c++98에서는 원하는 초기화를 명시적으로 표현 할 수 없음.(예를들면 컨테이너를 생성후에 직접 컨테이너에 값들을 추가해야만 했음)
이러한 문제점을 해결하고, 초기화 구문이 주는 혼동을 완화하기 위해서 C++11은 균일초기화(uniform initialization)을 도입했다.
이것은 어디서나 사용할 수 있고, 모든것을 표현할 수 있는 단 한 종류의 초기화 구문이다.

형식은 균일 초기화 구문은 중괄호를 사용하며, 줄여서 중괄호 초기화라고 표현하여 많이들 쓴다.
중괄호 초기화를 이용하면 이전에는 표현할 수 없었던 방식의 객체를 생성 가능

``` cpp
std::vector<int> v{1,2,3,4,5}; //v의 초기 내용은 1,2,3,4,5
```

또한 중괄호 구문은 비정적 자료 멤버의 기본 초기화 값을 지정하는 데에도 사용할 수 있다(C++11에서는 새로 생긴 기능 중 "="만 있는 초기화 구문으로도 사용 가능)
``` cpp
class Widget{ 
...
private:
     int x{ 0 }; //x의 초기값은 0
     int y = 0; //y의 초기값은 0
     int z(0);; //해당 초기화구문은 오류
```

반면 복사할 수 없는 객체(예를들면 std::atomic)은 중괄호나 괄호로는 초기화 할 수 있지만 "="로는 초기화 할 수 없다.
``` cpp
std::atomic<int> ai1{0}; //OK
std::atomic<int> ai2(0); //OK
std::atomic<int> ai3 = 0; //오류
```

중괄호초기화(균일초기화 = uniform intialization)는 위의 처음에 소개한 세가지 표현식 지정 방법 중 어디서나 사용할 수 있는 구문이다.
컨테이너의 초기화, non static 자료 멤버의 초기화, 복사할 수 없는 객체의 초기화 3가지

또한 중괄호 초기치의 강점 중 하나는 암묵적 좁히기 변환(narrowing conversion)을 방지한다.
어떤 표현식의 값을, 초기화하려는 객체의 형식으로 온전하게 표현할 수 있음이 보장되지 않는 경우, 컴파일러는 반드시 그 사실을 보고해야 함.

``` cpp
double x, y, z;
...
int sum1{ x + y + z};
// 오류! double들의 합을 int로 표현하지 못할 수 있음.
```

반면 괄호나 "="를 이용한 초기화는 이러한 좁히기 변환을 점검하지 않는다. 그런 점검을 강제하면 기존의 코드가 더 이상 컴파일되지 않는 경우가 너무 많아지기 때문!

``` cpp
double x, y, z;
...
int sum2( x + y + z);
int sum3 = x + y + z;
// 표현식의 값이 int에 맞게 잘려나갈 수 있음.
```

### 가장 성가신 구문 해석에 대해 자유롭다

``` cpp
Widget w1(10); //인수 10으로 Wiget 생성자를 호출
```

그런데 이와 거의 비슷한 구문을 이용해서 인수 없이 WIdget의 생성자를 호출하려하면, 사실은 객체가 아니라 함수를 선언하게된다.

``` cpp
Widget w2(); //가장 성가신 구문 해석! Widget을 돌려주는 w2라는 이름의 함수를 선언
```

위의 두가지 경우 함수의 선언인지, 객체의 생성자를 호출하는 것인지에 대해서 코드만 보고는 알 수 없다.
그래서 이러한 문제를 명확하게 처리하게 위해서 중괄호를 사용하면 문제를 겪지 않는다.

``` cpp
Widget w3{}; //인수 없이 Widget의 생성자 호출
```

지금까지 살펴본 중괄호 초기화의 장점으로는 3가지가 있다.
 암묵적인 좁히기 변환을 방지
다양한 문맥에서 사용 가능
C++의 성가신 구문 해석으로 부터 자유로움

### 중괄호 초기화의 단점

중괄호 초기치, std::initializer_list, 생성자 사이의 뒤얽힌 관계에서 발생한다.
(예를들면 의도했던 대로 행동하지 않는 경우가 발생할 수 있다)

먼저 항목2에서 설명되었듯이 auto로 선언된 변수에 대해서는 중괄호 초기치를 적용했을때 std::initializer_list 형식으로 연역되는 경우가 많았다.

``` cpp
class Widget {
public:
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
};
int main(void) {
       Widget w1(10, true); //첫번째 생성자 호출
       Widget w2{ 10, true }; //첫번째 생성자 호출
       Widget w3(10, 5.0); //두번째 생성자 호출
       Widget w4{ 10, 5.0 }; //두번째 생성자 호출
       getchar();
       return 0;
```

만약 생성자에 std::initializer_list를 매개변수로 받는 생성자가 없다면 합리적으로 의도한대로 생성자가 호출

그러나 생성자 중 하나 이상이 std::initializer_list 형식의 매개 변수를 선언한다면 중괄호 초기화 구문은 std::initializer_list를 받는 중복 적재 버전을 강하게 선호한다. 이떄 강하게 선호한다는 것은 조금이라도 중괄호 초기치가 쓰인 호출을 std::initializer_list를 받는 버전의 생성자 호출로 해석할 여지가 있으면, 그 해석을 선택한다.

``` cpp
class Widget {
public:
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       Widget(std::initializer_list<long double> il) {
              cout << "long double std::initializer_list 호출" << endl;
       }
};
int main(void) {
       Widget w1(10, true); //첫번째 생성자 호출
       Widget w2{ 10, true }; //std::initializer_list 생성자 호출(10과 true가 long double로 변환)
       Widget w3(10, 5.0); //두번째 생성자 호출
       Widget w4{ 10, 5.0 }; //std::initializer_list 생성자 호출(10과 5.0이 long double로 변환)
}
```

또한 보통 복사 생성이나 이동 생성이 일어났을 상황에서도 std::initializer_list 생성자가 끼어들어서 기회를 가로챈다.

``` cpp

class Widget {
public:
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       Widget(std::initializer_list<long double> il) {
              cout << "long double std::initializer_list 호출" << endl;
       }
};

Widget w4{ 10, 5.0 }; //std::initializer_list 생성자 호출(10과 5.0이 long double로 변환)
Widget w5(w4); //괄호사용, 복사 생성자 호출
Widget w6{ w4 }; //중괄호 사용, std::initializer_list 생성자 호출(w4가 float로 변환되고 그 float이 long double로 변환)
Widget w7(std::move(w4)); // 괄호 사용, 이동생성자 호출
Widget w8{ std::move(w4) }; //중괄호 사용, std::initializer_list 생성자 호출(w6에서와 마찬가지 변환)
```

``` cpp
class Widget {
public:
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       Widget(std::initializer_list<bool> il) {
              cout << "bool std::initializer_list 호출" << endl;
       }
};
int main(void) {
       Widget w{ 10, 5.0 };
          //오류! 좁히기 변환이 필요함
       getchar();
       return 0;
}
```

이 코드에서는 처음 두 생성자를 무시한다. (2번째 생성자가 완벽하게 인수 형식이 일치 하는데도 말이다)
std::initializer_list<bool> 을 받는 생성자를 호출하는데 10과 5.0을 각각 bool로 변환해야한다.
그런데 중괄호초기치에서는 좁히기 변환이 허용되지 않으므로, 컴파일 에러가 발생한다.

컴파일러가 std::initializer_list에 집착하지 않도록 하려면 중괄호 초기치의 인수형식이 std::initializer_list 안의 형식으로 변환하는 방법이 아예 없을 뿐이다. 이때는 중괄호 초기화를 사용하더라도 생성자를 호출하게된다(생성자를 호출하는 방식에서 축소 변환 또한 발생할 수 있다)

``` cpp
class Widget {
public:
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       Widget(std::initializer_list<std::string> il) {
              cout << "std::string std::initializer_list 호출" << endl;
       }
};
int main(void) {
       Widget w{ 10, 5.0 }; //각 인수들에 대해 std::string 형식으로 변환할 수 있는 방법이 없다
                                          //그래서 결국 생성자를 뒤져서 알맞은 형식을 찾는다.
       getchar();
       return 0;
}
```

만약 중괄호 초기치에서 중괄호안을 비우면 어떤일이 발생할까?
기본 생성자가 호출될까?, 아니면 std::initializer_list가 빈 상태의 초기치를 사용하여 객체를 생성하게될까?
답은 기본 생성자를 호출한다. 빈 중괄호쌍은 std::initializer_list가 아니라 인수 없음을 뜻한다.

``` cpp
class Widget {
public:
       Widget() { cout << "기본 생성자 호출" << endl; }
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       Widget(std::initializer_list<int> il) {
              cout << "int std::initializer_list 호출" << endl;
       }
};
int main(void) {
       Widget w1; // 기본 생성자 호출
       Widget w2{}; // 역시 기본 생성자 호출
       Widget w3(); // 함수 선언!
       getchar();
       return 0;
}
```

빈 std::initializer_list로 std::initializer_list 생성자를 호출하고 싶다면 빈 중괄호 쌍을 괄호로 감싸거나 빈 중괄호 쌍을 또다른 중괄호 쌍으로 감싸면 된다.

``` cpp
class Widget {
public:
       Widget() { cout << "기본 생성자 호출" << endl; }
       Widget(int i, bool b) {
              cout << "int, bool 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       
       Widget(int i, double d) {
              cout << "int, double 생성자 호출" << endl;
       } //std::initializer_list 매개 변수를 선언하지 않는 생성자
       Widget(std::initializer_list<int> il) {
              cout << "int std::initializer_list 호출" << endl;
       }
};
int main(void) {
       
       Widget w4({});  //std::initializer_list 생성자를 빈 초기치 목록으로 호출
       Widget w5{{}};//std::initializer_list 생성자를 빈 초기치 목록으로 호출
       getchar();
       return 0;
}
```
그렇다면 왜 이런 다양한 상황들에 대해서 다소 오버다 싶을정도로 많은 것들에 대해 알고는 있어야 하는 것일까?
그 이유는 std::vector를 보면 알 수 있따.

``` cpp
std::vector<int> v1(10, 20); // 비 std::initializer_list 생성자 사용, 모든 요소 값이 20인 , 10개 짜리 요소 벡터생성

std::vector<int> v2{10,20}; //std::initializer_list 생성자 사용, 10과 20인 두 요소를 담는 벡터 생성
```

주의해야 할점은 만약 클래스 작성시, 생성자 중에 std::initializer_list를 받는 함수가 하나 이상 존재하면 중괄호 초기화 구문을 이용할때 코드에서는 std::initializer_list 생성자들만 활용할 수 있다는 것을 알아야 한다. 따라서 std::initializer_list 생성자는 필요할때만 추가하는 것이 좋다.

또한 템플릿에서도 문제가 될 수 있다.
``` cpp
template<typename T, typename... Ts>
void doSomeWork(Ts&&... params)
{ 
     params... 으로부터 지역 T 객체를 생성
     T localObject1(std::forward<Ts>(params)...); //괄호를 사용
     
     T localObject2{std::forward<Ts>(params)...}; //중괄호 사용
}

//호출자
std::vector<int> v;
doSomeWork<std::vector<int>>(10,20);
```

위의  localObject1은 값이 20인 요소 10개인 vector 가 생성
localObject2는 10과 20을 가진 vector 가 생성

템플릿 함수 입장에서는 두가지 다 가능한생성 방법이고, 호출자에서 std::initializer_list멤버 생성자가 있는 클래스인지에 대한 판별을 할수 없기 때문에 직접 호출자를 보고 판단해야한다.

std::make_unique와 std::maker_shared가 해결해야했던 문제와 동일한데, 두 함수는 내부적으로 괄호를 사용하고, 인터페이스를 문서에 적시하여 이 문제를 해결함.
















