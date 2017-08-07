### 항목6 auto가 원치 않은 형식으로 연역될 때에는 명시적 형식의 초기치를 사용하라.

``` cpp
std::vector<bool> getBoolVec() {
       std::vector<bool> boolVec{ true, false, true, false };
       return boolVec;
}
int main(void) {
       auto boolElem = getBoolVec()[1]; //미정의 행동 유발
       bool boolElem2 = getBoolVec()[1]; //의도한 대로 실행
       cout << boolElem << endl;
       getchar();
       return 0;
}
```

위의 코드를 보자. 우리가 원하는 방식은 std::vector<bool> 형식의 벡터에서 1번 index의 값을 print하는 것이다.
상식적으로라면 auto가 연역되어 bool type을 띄고 있어야한다.
하지만 auto는 bool type으로 연역이 되지 않고, 해당 코드는 런타임 에러가 발생한다.
그런데 bool type으로 명시적인 타입을 지정해주면 의도한대로 실행이 된다.

### proxy class

결론 적으로 말하면 vector<bool>에서 operator[]가 돌려주는 것은 그 컨테이너의 한 요소에 대한 참조를 돌려주는 것이 아니다.
vector<bool> 일 경우 operator[]는 vector<bool>::reference 형식의 객체를 반환한다.(이 객체는 std::vector<bool>안에 포함된 객체)
이는 std::vector<bool>은 자신의 bool값들에 대해 1bit의 압축된 형태로 표현하도록 명시되어 있다. 그런데 c++에서는 비트에 대한 참조는 금지되어 있다.
즉 std::vector<bool>의 operator []는 bit에 대한 참조를 반환할수가 없게된다는 뜻이다. 따라서 우회책을 사용하는데 bool& 처럼 작동하는 객체를 돌려주는 방법을 사용한다.
이때 사용되는 객체가 std::vector<bool>::reference 이다.

``` cpp
bool boolElem = getBoolVec()[1]; 
```

getBoolVec은 std::vector<bool>객체를 반환. 그 객체에 대해 operator[]가 호출. operator[]는 std::vector<bool>::reference 객체를 돌려주며, 그 객체는 암묵적으로 bool로 변환되어 boolElem의 초기화 값으로 쓰인다. 즉 의도한 대로 동작.

``` cpp
auto boolElem = getBoolVec()[1]; 
```

다음 코드는 auto에 의해 형식이 연역이 된다. 
이때 std::vector<bool>::reference는 해당 비트를 해당 bool값에 대한 bit가 저장된 주소의 pointer 값과 offset으로 구성된다(구현 방법에 따라 다르긴 하다)
그럼 boolElem은 pointer와 offset의 조합이 되는데 getBoolVec()은 임시객체(std::vector<bool>)을 반환하므로 해당 줄다음에는 메모리에서 해제가 된다.
즉, boolElme이 갖고있는 pointer와 offset에 해당하는 메모리는 해제가 되어 없어지고, 이를 참조하게되면 미정의 행동을 하게된다.

이렇게 특정상황에서 암묵적인 변환을 허용하여 특정 형식을 흉내ㅐ고 보강하는 것의 역할을 하는 객체를 proxy 객체라 한다.
(shared_ptr, unique_ptr 등도 proxy class다)

### 해결책

그렇다면 어떻게 해결해야할까?
결론 부터 말하면 형식 명시 초기치 관용구를 사용하는 것이다. 이 방법은 초기화 표현식의 형식을 auto가 연역하고자 하는 형식으로 캐스팅 해버리는 것이다.

``` cpp
auto boolElem = static_cast<bool>(getBoolVec()[1]); 
```
std::vector<bool>::reference는 명시적인 bool type으로 변환을 수행하며 초기값을 구성하는데에 쓰이게 된다.

또한 표현식이 산출하는 형식과는 다른 형식으로 변수를 생성하고자 할 때 이 방법을 활용 할 수 있다.

``` cpp
double getDoubeValue() {
       double test = 0.35792;
       return test;
}
int main(void) {
       float fValue = getDoubeValue(); //암묵적 변환이 일어나며, 이는 이 코드를 짜지 않은 사람은 어떤 의도로 이렇게 했는지 알 수 없다.
       auto fValue2 = static_cast<float>(getDoubeValue()); //명시적으로 float로 변환을 시키는 의도를 드러냄
       getchar();
       return 0;
}
```



