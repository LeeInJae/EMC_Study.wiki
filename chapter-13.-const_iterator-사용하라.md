### const_iterator를 사용하자

STL에서 const_iterator를 많이 쓰게 되는데 이는 const T* 와 비슷하다고 보면 이해가 쉽다. 즉 pointer 변수가 가리키는 메모리 주소의 값을 바꿀 수 없다.(포인터 자체의 값은 바꿀 수 있음)
const는 많이 쓸수록 이점이 있는데, STL에서도 iterator를 얻어서 가리키는 대상에 대한 수정이 필요없다면 const_iterator를 쓰는 것이 좋다.

C++ 98에서는 상당히 쓰기가 불편했다.

``` cpp
std::vector<int> values;
//casting을 이용한 방법
std::vector<int>::const_iterator ci = std::find(static_cast<std::vector<int>::const_iterator >(values.begin()),
       static_cast<std::vector<int>::const_iterator >(values.end()), 1983);
//const reference를 이용한 방법
const std::vector<int>& cvalues = values;
std::vector<int>::const_iterator ci2 = std::find(cvalues.begin(), cvalues.end(), 1983);
values.insert(static_cast<std::vector<int>::iterator >(ci2), 1998); //const_iterator 에서 iterator 로의 변경은 불가능하다.
```

위의 코드를 해석해보자.
의도하고자 하는 것은 '1983 이라는 값을 가진 위치에 , 1998 이라는 새로운 원소를 삽입' 하는 과정이다.
그런데 C++ 98에서는 위와같이 const_iterator를 쓰기가 아주 불편했다.

1. static_cast를 사용.
- 해당 방법은 const_iterator로 강제적인 casting을 통해 const_iterator를 얻어오는 방식이다. 

2. 두번째 방법은 벡터 자체를 const vector&로 받고, insert시 다시 iterator로의(const가 없는) 강제 캐스팅을 통한 방식이다.

정리하면
- const 가 아닌 container에서는 const_iterator를 얻어올 수 없다. => 강제캐스팅 해야함
- const 가 아닌 container에서 insert를 하기 위해서는 const가 없는 보통의 iterator가 필요하다.
- const_iterator를 iterator로 변경하는 것은 불가능하다.(반대는 가능)

따라서 사실 위의 코드는 C++98에서 컴파일자체가 되지 않는 코드이다.

### C++11에서는 편하게 쓸 수 있다.

1. cbegin, cend라는 멤버함수가 STL container에 생겼고 이를 통해 const가 아닌 container라도 const_iterator를 얻어 올 수 있다.
2. insert 및 erase 처럼 iterator를 받는 멤버함수들이 const_iterator로도 매개변수를 받을 수 있게 되었다.

``` cpp
std::vector<int> values;
//cbegin, cend 을 이용하면 const_iterator를 얻어 올 수 있다.
auto it = std::find(values.cbegin(), values.cend(), 1983);
values.insert(it, 1998); //insert 함수에 const_iterator를 사용할 수 있음.
```
따라서 이처럼 매우 편하게 쓸 수 있게 되었다.

std::cbegin, std::cend를 통하여 어떤 container가 오든 cosnt_iterator를 얻어올 수 있도록 template으로 작업이 되어있다.(일반화 시킴)

그런데 위의 코드는 c++14에서만 돌아간다(c++11에서는 std::cbegin, std::cend가 없다.)
만약 위와같은 코드를 c++11에서도 사용하고 싶다면 다음과 같이 만들어주면된다.

``` cpp
template <class C>
auto cbegin(const C& container) -> decltype(std::begin(container))
{
       return std::begin(container);
}
```


1. 위와같이 cbegin template 메서드를 만든다.
2. container가 어떤것이 오든, 해당 conatainer에 대한 paramType을 const로 받고, 이를 std::begin(container)의 타입으로 명시하여 리턴 타입을 정해준다.
3. const_iteartor가 return이 된다.
즉 이렇게 필요한 경우 직접 만들어 쓰면된다.


















