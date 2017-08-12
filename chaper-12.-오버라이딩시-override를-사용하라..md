oevrriding 은 아주 빈번하게 쓰는 프로그래밍 기법이다. overriding에 대해서 기초가 되는 내용부터 짚고 넘어가보자

### overriding 의 조건 

- 부모 클래스의 함수가 가상 함수여야 한다.
- 부모 클래스의 함수 이름과 자식 클래스의 함수의 이름이 같아야 한다.(소멸자 제외)
- 부모 클래스의 함수의 매개변수와, 자식클래의 함수의 매개변수도 같아야 한다.
- 부모 클래스의 함수와 자식 클래스의 함수의 상수성도 같아야 한다.
- 부모 클래스의 함수와 자식 클래스의 함수의 리턴타입과 예외 지정이 서로 호환되어야 한다.

c++ 11에서 추가된 조건으로는
- 부모 클래스의 함수와 자식 클래스의 함수의 레퍼런스 지정자 또한 같아야 한다.

그런데 저러한 조건이 너무 당연하다고 알고 있을 수 있지만... 의도치 못하게 실수하는 경우들이 나올 수 있다.
즉, 해당 6가지의 조건 중 어느 한가지라도 실패하면 의도하지 않는 방향으로 동작할 수 있다. 

다음의 예시를 보자.

``` cpp
class Base
{
public:
       virtual void mf1() const;
       virtual void mf2(int x);
       virtual void mf3() &;
       void mf4() const;
};
class Derived : public Base
{
public:
       virtual void mf1(); //상수성이 다르다
       virtual void mf2(unsigned int x); //매개변수의 타입이 달드ㅏ
       virtual void mf3() &&; //레퍼런스 지정자가 다르다
       void mf4() const; //virtual 키워드가 없다.
};
```

위의 코드가 의도한 것은 mf1 ~ mf4까지 모든 멤버 함수들에 대해서 dervied 클래스는 해당 함수를 overriding 하려고 했지만 그렇게 되지 않는다 그러한 이유는 무엇일까?
위에 코멘트 해놓았지만, 해당하는 경우는 언제든지 실수할수 있는 부분이다. 따라서 이러한 실수를 줄이기 위해서 명시적인 override 키워드를 제공하고 있다.

``` cpp
class Base
{
public:
       virtual void mf1() const;
       virtual void mf2(int x);
       virtual void mf3() &;
       void mf4() const;
};
class Derived : public Base
{
public:
       virtual void mf1() override; //상수성이 다르다
       virtual void mf2(unsigned int x) override; //매개변수의 타입이 달드ㅏ
       virtual void mf3() && override; //레퍼런스 지정자가 다르다
       void mf4() const override; //virtual 키워드가 없다.
};
```

이렇게 override키워드를 붙이면 컴파일러는 알아서, overriding에 해당하는 조건들을 체크하고 그 조건중 맞지 않는 부분이 있다면 compile error를 내게 된다.
또한 추가적으로 override 키워드를 붙이면 앞에 virtual 키워드가 필요없다(optional)

참고로 final 키워드는 클래스와 멤버함수에 붙일 수 있는데 class 에 붙이면 해당 class를 상속받지 못하게 하는 것이고,  멤버함수에 붙이면 해당 함수를 더이상 overriding 하지 말라는 것이다.

### 레퍼런스 지정자
c++11에서 lvalue, rvalue 개념에서 비롯된 개념이다. 해당 인스턴스가 lvalue일때만 호출 할 수 있는 멤버와, rvalue일때만 호출할 수 있는 함수를 지정할 수 있다.

``` cpp
class Widget
{
public:
       using DataType = std::vector<double>;

          // lvalue 인스턴스만 호출 가능
       DataType& data() &
       {
              //복사생성자호출
              cout << u8"copy" << endl;
              return values;
       }
       //rvalue 인스턴스만 호출 가능
       DataType data() &&
       {
              //이동생성자 호출
              cout << u8"move" << endl;
              return std::move(values);
       }
private:
       DataType values;
};
Widget makeWidget() {
       Widget netWidget;
       return netWidget;
}// factory 함수
int main(void)
{
       Widget w;
       auto vals1 = w.data(); // 복사 생성자 호출
       auto vals2 = makeWidget().data(); // 이동 생성자 호출
       getchar();
       return 0;
}
```
