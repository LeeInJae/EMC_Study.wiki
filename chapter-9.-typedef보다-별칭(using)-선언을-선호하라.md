어떤 상황에서 typedef 를 써왔던가?
그전에 먼저 STL 컨테이너들의 사용은 바람직한 것이고, 스마트 포인터의 사용 역시 바람직하다는 점에 동의를 한다면(뒤에 설명을 보면 왜 좋은지 알게될 것이다..?)
그렇다면 이러한 형식이 쓰여질 가능성은 충분히 있다.

``` cpp
std::unique_ptr<std::unordered_map<std::string, std::string>>
```

이러한 형식을 여러번 입력하는 것은 상상하기도 싫다. 그럼 어떻게 하는 것이 좋을까?
c++98의 유물인 typedef를 쓰면 된다. (C++11에서도 typedef가 작동하지만, c++11은 별칭선언 이라는 것도 제공한다)

 ``` cpp
typedef std::unique_ptr<std::unordered_map<std::string, std::string>> UPtrMapSS;
```

c+11의 별칭 선언은 다음과 같다.
``` cpp
using UPtrMapSS = std::unique_ptr<std::unordered_map<std::string, std::string>>
```

typedef와 별칭 선언이 하는 일은 정확히 동일하다. 
먼저 함수 포인터가 관여하는 형식을 다룰 때는 별칭 선언 쪽을 더 쉽게 이해하는 사람들이 많다는 점을 짚고 넘어간다.

``` cpp
//FP는 int 하나와 constt std::string& 하나를 받고 아무것도 돌려주지 않는 함수와 동의어.
typedef void (*FP)(int, const std::string&);
using FP = void (*)(int, const std::string&);
```

그리고 템플릿에서는 더욱더 명시적은 장점을 드러낸다
예를들어 커스텀 할당자를 사용하는 linked list를 정의한다고 하자
Q. 커스텀 할당자. 활용 및 사용 예시

``` cpp
template<typename T>
using MyAllocList = std::list<T, MyAlloc<T>>; 
MyAllocList<Widget> lw; //MyAllocList<T>는 std::list<T, MyALloc<T>>와 동의어이다.
```

typedef로는 좀 더 수고를 들여야 한다.
``` cpp
template<typename T>
struct MyAllocList {
     typedef std::list<T, MyAlloc<T>> type;
};
MyAllocList<Widget>::type list
```
여기까진 그렇다쳐도 상황은 더 나빠질 수 있다. 위의 typedef를 템플릿과 같이 쓴다고 가정해보자.
``` cpp
template<typename T>
class Widget
{
     private:
          typename MyAllocList<T>::type list; //Widget<T>에는 MyAllocList<T>형식의 자료 멤버가 있다.
};
```

탬플릿 매개변수로 지정된 형식의 객체들을 담는 linked list를 생성하려는 목적으로 템플릿 안에서 typedef를 사용하려면 typedef 이름 앞에 typename을 붙여아 한다.
위에서 MyAllocList<T>::type은 템플릿 매개변수 T에 의존적이며, C++은 의존적 형식의 이름 앞에는 typename을 붙여아한다는 규칙이 있다.(이것은 타입이다 라고 컴파일러에게 알려줘야 하는 것이라 보면 됨)
MyAllocList<T>::type은 다르게 해석될 여지가 있다는 것은 다은 코드를 보자.(템플릿 특수화 과정에서 발생가능)

``` cpp
class Wine {...};

template<>
class MyAllocList<Wine> {
     private:
          enum class WineType { White, Red,Rose};
          WineType type;
};

```
이경우 MyAllocList<Wine>::type은 형식을 지칭하지 않는다. Wine으로 Widget을 인스턴스화 하면 Widget 템플릿 안의 MyAllocList<T>::type은 형식이 아니라 자료 멤버를 지칭. 

반면 별칭을 활용하면 typename, ::type 접미어도 붙일 필요없다. 이미 별칭 선언을 통해 MyAllocList는 형식임을 컴파일러가 알기 때문이다.
``` cpp

template<typename T>
using MyAllocList = std::list<T, MyAlloc<T>>;
 
template<typename T>
class Widget
{
     private:
          MyAllocList<T> list; //typename 없음, ::type 없음
};
```

또한 템플릿에서 T에 대한 타입에 대해 변형하여 작업을 해야하는 경우가 발생하는 경험을 할 수 있따(거의 확실히...)
C++11 에서는 이를 형식 특질이라 하며, <type_traits> 헤더 안에 있는 일단의 템플릿들을 말한다.

``` cpp
std::remove_const<T>::type //const T -> T
std::remove_reference<T>::type // T&,T&& -> T
std::add_lvalue_reference<T>::type // T -> T&

template<typename T>
void check(T& a, T& b) {
       //T c = 3; //T가 const int여서 c의 값을 변경할 수 없음
       //c = 200; //컴파일 에러
       typename std::remove_const<T>::type d = 3; //T 에 대한 const 성을 제거해서 d 의 타입은 int가 됨
       d = 200;
};
int main(void) {
       const int num1 = 10;
       const int num2 = 20;
       check(num1, num2);
       getchar();
       return 0;
}
```

위와 같은 경우 c++11 버전은 struct와 typedef를 사용해서 구현되어 있기 때문에
C++ 14에서는 이를 보완한 별칭으로써 제공을 해준다.

``` cpp
std::remove_const<T>::type //C++11
std::remove_const_t<T> //C++14

std::remove_reference<T>::type //C++11
std::remove_reference_t<T> //C++14

std::add_lvalue_reference<T>::type // C++11
std::add_lvalue_reference_t<T> // C++14
```
``` cpp
template<typename T>
void check(T& a, T& b) {
       std::remove_const_t<T> e = 3; //c++14에서는 별칭으로 형식 특질 제공
       e = 200;
};
int main(void) {
       const int num1 = 10;
       const int num2 = 20;
       check(num1, num2);
       getchar();
       return 0;
}
```

c++14가 아니라면 c++11에서의 별칭 선언을 통해서 c++14와 똑같은 별칭을 만들어 쓸 수 있따.
``` cpp
template <class T>
using remove_const_t = typename remove_const<T>::type;

template <class T>
using remove_reference_t = typename remove_reference<T>::type;

template <class T>
using add_lvalue_reference_t = typename add_lvalue_reference<T>::type;
```



















































