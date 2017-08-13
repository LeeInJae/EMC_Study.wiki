### special member function

special member function이란 명시하지 않아도 자동으로 생성될 수 있는 멤버 함수들을 말한다.
C++ 98 에는 기본 생성자, 기본 파괴자, 복사 생성자, 복사 대입 연사자라는 4개의 special member function이 존재한다.

C++ 11에는 이동 생성자, 이동 대입 연산자 라는 special member function 이 더 추가 되었다.

이 함수들은 유저가 정의하지 않았다면 컴파일러가 자동생성 해준다(public, inline, non-static)
정의를 하면 자동으로 생성해주지 않는다.

``` cpp
class Widget
{
public:
       Widget(Widget&& rhs);     //이동 생성자
       Widget& operator =(Widget&& rhs); //이동 대입 연산자
}; 
```

### move와 copy의 관계

그런데 모든 타입에 대해서 move연산이 실제로 move를 수행하는 것은 아니다. 이동생성자와 이동 대입 연산자는 static이 아닌 모든 멤버를 모두 이동시키고, 상속된 클래스라면 자신의 부모에 해당하는 부분도 모두 이동시킨다. 

이동생성자와 이동 대입 연산자는 실제로는 이동을 시킨다고했지만 정확하게는 이동하길 요청한다라는 것과 같다. 왜냐하면 C++98에서 이동연산을 제공하지 않았던 클래스들에 대해서는 실제로 복사가 일어나기 때문이다. 

### copy 생성자, 대입 연산자의 생성시점

copy 생성자와 copy 대입 연산자의 자동 생성은 독립적이다. 
copy 생성자를 선언했고, copy 대입 연산자를 선언하지 않았다 -> copy 생성자는 자동으로 생성하지 않고, 대입 연산자는 자동 생성
copy 생성자를 선언안했고, copy 대입 연산자를 선언했다. -> copy 생성자는 자동으로 생성되고, copy 대입 연산자는 자동으로 생성하지 않는다.
즉 서로 자동생성하는 부분에 대해서 관여하지 않는다. 
1. 복사생성(복사대입 연산) 이 필요하다
2. 없으면 자동생성 한다.

### move 생성자와 move 대입 연산자의 생성시점

만약에 직접 명시 하지 않는다면 자동으로 생성된다. 둘 중 하나라도 명시되어 있다면, 어느것도 자동으로 생성되지 않는다. 
어떻게보면 합리적이라 할 수 있다. 자동으로 생성되는 이동 생성자, 이동 대입 연산자를 사용하지 않기위해 따로 정의를 했다면(둘 중 하나만 정의했다고 하더라도),
나머지 정의하지 않은 것도 자동으로 생성한 것은 의도하지 않은 기능일 확률이 있기 때문이다. 그래서 둘 중 하나라도 정의 했다면, 나머지 하나는 자동으로 생성되지 않는다.

또한 c++11에서는 좀 더 까다로운 자동생성 조건을 체크한다.
복사생성자나 대입연산자가 선언되어있기만해도 move 생성자와 move 대입 연산자를 생성하지 않는다. 기존 디폴트 복사생성자나 대입연산자 보다 더 많은 기능을 필요로 해서 직접 정의 했다면 move 연산 또한 자동생성하는 것으로는 안되겠거니... 하고 컴파일러가 판단하기 때문이다. 
더불어 move 연산자가 선언이 되어있다면 복사생성자, 복사 대입 연산자도 자동으로 생성하지 않는다. (위와 같은 똑같은 컴파일러의 판단에 따라서)


### Rule of Three

복사 생성자, 복사 대입 연산자, 소멸자 셋 중 하나라도 선언했다면 나머지를 전부 다 선언해주어야 한다. 일반적으로 3개 중 하나라도 선언했다면 나머지들도 직접 선언해서 사용할 필요가 있다고 판단되어지기 때문이다.
일반적으로 복사생성자가 필요한 경우는 클래스 내부에서 자원 관리를 하는 것이 있는 경우이다. (깊은 복사가 필요하거나 할때)
그렇다면 깊은 복사를 했다고 쳤을때, 복사 대입 연산자를 통해서 깊은 복사를 구현해주어야 함으로 복사 대입 연산자도 필요해질 것이다.
역시 깊은 복사를 했기 때문에, 자원 해제의 적절한 메모리 해제를 위해 소멸자도 구현해 줄 필요가 있다.

그런데 이 Rule of Three에 대해서 규칙이 조금 다르게 적용이 된다. C++ 98에서는 소멸자의 선언이 복사 생성자나, 복사 대입 연산자의 자동 생성에 영향을 전혀 주지 않는다. 그런데 이것은 C++11 에서도 마찬가지이다 왜냐하면 소멸자를 직접 선언한 것에 대해 엄격한 새로운 규칙을 선언하여, 복사대입 연산자 복사 생성자를 자동으로 생성해주지 않는다면 기존 legacy 코드에서 일일히 전부 다시 새로 복사생성자 ,복사 대입 연산자를 만들어 주어야하는 일이 벌어질 수 있기 때문이다. 즉 Rule of Three  는 move 연산자에 대해서만 엄격하게 적용된다는 것이다.

### move 생성자가 자동으로 생성되는 조건

- move 연산자들이 정의 되지 않았을때
- copy 연산자들이 정의 되지 않았을때(복사생성자, 복사대입 연삱)
- 소멸자가 정의 되지 않았을때

위의 3가지를 만족해야만 자동으로 move 연산자를 생성해준다.

### default 선언

그래도 C++에서는 위와 같은 이유라 move 연산자에서만 엄격한 rule of three를 적용하지만, 복사 생성자에 대한 경우에도 rule of three를 따르지 않는 경우에 대해서 권장하지 않는다(deprecated). 그래서 고안한 방법이, default 키워드이다. 

``` cpp
class Widget {
public:
…
~Widget();                          // 소멸자를 따로 선언
Widget(const Widget&) = default;    // default 키워드를 선언하여 해당 복사 생성자는 그냥 자동 생성함수를 쓰겠다 라고 선언
Widget& operator=(const Widget&) = default; // //default 키워드를 선언하여 해당 복사 대입 연산자는 그냥 자동 생성함수를 쓰겠다라고 선언 
…
};
```

다음과 같이 Base클래스에서 (부모클래스) 소멸자를 가상 소멸자로 반드시 선언해야하는데 이렇게 되면 반드시 move와 copy 복사 생성자, 대입 연산자를 정의 해주어야한다(rule of three).
그럴때 간단하게 자동 생성함수를 쓰겠다는 default 키워드를 사용할 수 있다.

``` cpp
class Base
{
public:
    virtual ~Base() = default;

    Base(Base&&) = default;
    Base& operator=(Base&&) = default;

    Base(const Base&) = default;
    Base& operator=(const Base&) = default;
};
```

### default 키워드를 사용하여 명시성을 높인다

다음과 같은 문자열을 관리하는 클래스가 있다고 해보자.
복사생성자, 복사 대입 연산자, 소멸자가 선언되어 있지 않으므로 move 연산자도 자동으로 새성된다.

``` cpp
class StringTable
{
public:
    StringTable() {}

private:
    std::map<int, std::string> values;
};
```

그런데 loging 기능을 넣어서 위의 클래스에 소멸자를 다시 추가하였다.

``` cpp
class StringTable
{
public:
    StringTable()
    { log("StringTable create."); }

    ~StringTable()
    { log("StringTable destroy."; }

private:
    std::map<int, std::string> value;
};
```

소멸자를 추가하였으므로 이제 move 연산자는 자동으로 생성되지 않는다. 언뜻보기에 무엇이 문제가 될지 알 수 없다.
왜냐하면 move 연산이 없다고 하더라도, 해당 기능을 copy연산으로 대체가능하기 때문이다(맨위에 설명했듯이 move라는 것은 move 연산을 해줘라고 요청을 하는 것이고, move 연산이 있을때만 수행하며, 없다면 copy를 수행한다)
여기에서 바로 성능상에서 매우 큰 차이가 발생할 수 있는 여지가 있다. 만약 다음과 같은 경우를 생각해보자.

``` cpp
StringTable MakeStringTable(); //StringTable을 반환하는 factory 함수
StringTable table = MakeStringTable(); //해당 함수가 리턴하는 값은 오른값이므로, move 연산자를 호출 하지만 move 연산자가 없으므로 복사생성자가 호출!
```
즉 위와 같은 상황에서 map을 복사해버리는 상황이 발생해버린다. 성능에서 엄청난 차이가 발생할 수 있다.
따라서 이러한 상황을 방지하기 위해 default 연산자를 사용하여 자동 생성함수를 사용하겠다라고 명시적으로 표현하는 것이 좋다.

``` cpp
class StringTable {
public:
   StringTable()
   { makeLogEntry("Creating StringTable object"); }
   ~StringTable() 
   { makeLogEntry("Destroying StringTable object"); }

   StringTable(const StringTable&) = default;   
   StringTable& operator=(const StringTable&) = default;
   StringTable(const StringTable&&) = default;   
   StringTable& operator=(const StringTable&&) = default;

private:
   std::map<int, std::string> values;
};
...
StringTable table = MakeStringTable(); //이제는 move 연산자가 있으므로 move 연산자를 호출(복사 아님)
```

### special member function의 자동생성 규칙

1. default constructor  : 클래스가 소멸자를 선언하지 않았다면 자동 생성.
2. destructor : 부모가 virtual 이면 자식 클래스의 소멸자도 virtual성격을 띔.
3. copy : copy 관련 생성자, 대입연산자가 선언되지 않고, move 연산자가 선언되지 않았을때 자동생성. 다른 copy연산이나, 소멸자가 있는경우에도 자동생성 되던 것들은 deprecated.
4. move : copy, move, 소멸자가 모두 정의되지 않았을때 자동생성






