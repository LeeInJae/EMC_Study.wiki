### 항목 5.  명시적 형식 선언보다는 auto를 선호하라.

auto를 잘 활용하면 타자의 양이 줄어들 뿐만 아니라, 형식을 직접 지정했을 때 겪게 되는 정확성 문제와 성능 문제도 방지할 수 있다.
하지만 그렇게 auto를 잘 활용하려면 auto에 대한 연역을 제대로 알아야만 한다.
auto를 포기하고 형식을 명시적으로 지정하는 것은 최대한 피하는 것이 좋다.

#### auto를 쓰면 좋은점1 - STL을 사용할때 iterator를 많이쓰게 되는데 이때 auto를 사용하면 매우 간단하게 iterator를 사용할 수 있다.

다음과 같은 코드가 있을때 auto를 사용하면  typename std::iterator_traits<It>::value_type currValue 을 쓰는 번거로움을 없앨 수 있다.
반복자가 가리키는 값의 형식을 "typename std::iterator_traits<T>::value_type" 이라고 선언하는 것은 매우 불편하고, 모르면 못쓴다.
``` cpp
template<typename It>
void dwim(It a) {
       typename std::iterator_traits<It>::value_type currValue = *a;
       auto autoValue = *a;
       cout << "currvalue = " << currValue << endl;
       cout << "autoValue = " << autoValue << endl;
}
int main(void) {
       std::vector<int> intVec{ 10,20,-5,3 };
       dwim(intVec.begin());
       getchar();
       return;
} 
```

#### auto를 쓰면 좋은점2 - 초기화에 대한 걱정이없다

``` cpp
int x1;//미정의 값
//auto x2;    //auto의 형식을 추론할 수 없다고 컴파일러는 에러를 뱉는다.
auto x3 = 30;
```

예를들면 위와같이 변수를 형식을 지정하여 선언할때에는 초기화하지 않더라도 선언이 가능하다. 그런데 초기화되지 않은 변수는 어떤 값을 가지고 있을지 모르므로 의도하지 않게 프로그램 실행이 흘러 갈 수 있다. 그런데 auto를 사용하면 해당 변수에 대한 초기화를 반드시 진행하여야하고, 만약 초기값을 지정하지 않는다면 컴파일러는 'auto의 형식을 추론할 수 없다'고 compile error을 내게 된다.

#### auto를 쓰면 좋은점3 - 명시하기 까다로운 타입이 있을때 유용하게 쓰일 수 있다.

``` cpp
class AA {
public:
       AA() {};
       AA(int a) : number(a) { cout << "ctor" << endl; };
       int number = 10;
};
//람다함수를 auto를 사용하여 간단하게 형식을 연역할 수 있다.(c++14에서는 매개변수도 auto 가능)
auto func1 = [](const auto& a) {
       cout << endl << "func1" << endl;
       for (const auto& elem : a) {
              cout << "AA number = " << elem->number << endl;
       }
};
//c++14가 아니면 매개변수는 직접 지정(c++14부터 auto 가능)
auto func2 = [](const std::vector<AA*>& a) {
       cout << endl << "func2" << endl;
       for (const auto& elem : a) {
              cout << "AA number = " << elem->number << endl;
       }
};

AA a(1), b(2), c(3), d(4);
std::vector<AA*> pointerVec{ &a,&b,&c,&d };
func1(pointerVec);
func2(pointerVec);
```

auto를 사용하지않고, 직접 함수포인터나 std::function을 사용해서 해당 함수를 받을 수도 있다.
``` cpp
std::function<void(std::vector<AA*>&)> func3 = [](const std::vector<AA*>& a) {
       cout << endl << "std::function" << endl;
       for (const auto& elem : a) {
              cout << "AA number = " << elem->number << endl;
       }
};

AA a(1), b(2), c(3), d(4);
std::vector<AA*> pointerVec{ &a,&b,&c,&d };
func3(pointerVec);
```

``` cpp
void func(const std::vector<AA*>& a) {
       cout << endl << "std::funcPtr" << endl;
       for (const auto& elem : a) {
              cout << "AA number = " << elem->number << endl;
       }
};
void(*funcPtr)(const std::vector<AA*>&) = &func;
AA a(1), b(2), c(3), d(4);
std::vector<AA*> pointerVec{ &a,&b,&c,&d };
func4(pointerVec);
```

std::function이나 함수 포인터를 선언했을때 함수의 형식을 직접 선언해주어야한다는 번거로움이 있다. 그리고 비단 이렇게 형식을 쉽게 지정할 수 있다는 것만이 auto의 장점은 아니다.
그전에 먼저
함수포인터, std::function, auto와의 관계를 알아보자(다음 스터디 때 정리)
간단히 설명하면 함수포인터의 단점을 극복한 것이 std::function이며 std::function에서의 단점을 극복할 수 있는 방법이 auto이다.


std::function보다 auto를 써야하는 이유는 std:;function을 썼을때보다 속도나 메모리 면에서도 우수하기 때문이다.
auto를 썼을때는 정확히 closuer를 쓰는 만큼만의 메모리를 사용하지만 std::function은 모든 종류의 호출 가능한 오브젝트들에 대해서 제대로 동작이 되어야 하기 때문에 더 많은 메모리를 차지하게 된다.
그래서 단순히 형식을 길게쳐야 한다는 것을 넘어서 속도나 메모리상으로도 이득이 있기 때문에 std::function 보다는 auto를 사용하는 것이 좋다.

#### auto를 쓰면 좋은점4 - 32bit? 64bit?

``` cpp
cout << "64bit " << sizeof(std::vector<int>::size_type) << endl;//64bit 환경에서 8byte
cout << "32bit " << sizeof(std::vector<int>::size_type) << endl;//32bit 환경에서 4byte
unsigned size1 = pointerVec.size(); //unsigned는 32/64bit 모두 4byte
auto size2 = pointerVec.size();//auto로 받으면 어떠한 환경에서도 전부 올바르게 연역 가능
```

다음과 같이 vector의 size를 받는 변수가 있다고 해보자. vector의 size 타입은 std::vector<int>::size_type이고, 32bit냐 64bit냐에 따라서 이 크기는 각각 다르다
그런데 unsigned size1에서 unsigned 는 32,64bit 환경 모두에서 4byte이므로 64bit에서 문제가 될 수 있다. 하지만 auto는 알아서 타입을 변환해주기때문에 64bit에서도 의도한대로 동작한다.

#### auto를 쓰면 좋은점5 - 명시적인 타입에 대해서 잘 모를때 auto를 사용하면 똑똑하게 잘 처리해준다.
``` cpp
std::unordered_map<std::string, int> m{ {"lee", 29}, {"tak", 29 }, {"ku", 40} };
for (const std::pair<std::string, int>& p : m) {
//p를 활용해 무언가를 수행
}
```

위의 코드를 보자. unordered_map을 사용했다. unorderd_map의 내부 자료는 std::pair로 저장이 되어있다(key,value).
std::unordered_map<std::string, int> m 을 선언했는데, 이때 std::pair 타입은 std::pair<const std::string, int>가 된다.(왜냐하면 key값은 수정되면 안되기때문이다)
하지만 우리는 for loop에서 const를 빼먹었다(의도했든 의도하지 않았든 충분히 할 수 있는 실수)
그렇게되면 compiler는 어떻게든 p의 타입에 맞게 m의 데이터를 맞추기 위해서 p의 타입에 맞는 임시객체를 생성 후 m의 값을 대입시킨다.
우리가 알지 못했던 상황에서 아주 큰 문제가 발생할 수 있다.(무분별한 임시객체 생성)
그리고 이 임시객체는 loop가 끝나면 객체도 함께없어진다.
이런 경우에도 auto를 사용하면 정확한 타입을 추론해주기 때문에 실수를 방지할 수 있다.

``` cpp
std::unordered_map<std::string, int> m{ {"lee", 29}, {"tak", 29 }, {"ku", 40} };
for (const auto&p : m) {
      //p를 활용해 무언가를 수행
      //std::pair<const std::string, int>로 정확한 타입이 추론
}
     
for (auto& p : m) {
      //p를 활용해 무언가를 수행
      // 직접 m에 있는 element를 참조로 가리키게 할 수 있다.
     p.second = 200;
}
```
위와같은 상황에서 auto를 사용하면  암묵적인 형식변환이 일어나지 않게 하고, container에 담긴 element의 주소를 직접 참조할 수 있다.

#### auto를 쓰면 좋은점6 - 프로그래밍시에 도움이된다(리팩토링, 타입 변경 등)
``` cpp
int number = 100;
int number2 = number;
int number3 = number;
int number4 = number;
//..
int number100 = number;
double number = 100;
auto number2 = number;
auto number3 = number;
auto number4 = number;
//..
auto number100 = number;
```
위와 같이 극단적인 상황이 있다고 해보자. 처음에는 number를 int 형식이라고 지정했지만 만약에 개발과정 및 리팩토링 과정에서 number의 타입을 double로 변경해야할 필요가 있다면
99개의 변수에 대해서 직접 type을 다 변경해주어야한다. 하지만 auto를 지정하면 이러한 불편을 겪지 않아도 된다.

### 다음 스터디 때 준비해야하는 상황
- 함수포인터 std::function auto에 대한 정의 및 비교
- closure 개념
- 함수객체