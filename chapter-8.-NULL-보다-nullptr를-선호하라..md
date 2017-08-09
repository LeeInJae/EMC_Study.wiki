#### 요점
리터럴 0 은 int이지 포인터가 아니다. 다만 포인터만 사용할 수 있는 위치에 0이 있으면 C++은 마지못해 그것을 NULL pointer로 해석하긴 한다. 하지만 최후의 수단일 뿐이다.
마찬가지로 NULL 또한 포인터형식이 아니기 때문에 리터럴 0과 마찬가지 취급을 해도 좋다.

책의 예시처럼 NULL은 이러한 혼동을 자주 불러일으켰다.

``` cpp
void f(int); 
void f(bool);
void f(void*);

f(0); //f(void*)가 아니라 f(int)를 호출. 왜냐하면 C++은 0은 int로 인식하는것이 디폴트이기 때문이다.
f(NULL); //컴파일러에 따라 컴파일되지 않을 수 잇지만 보통은 f(int)를 호출한다. f(void*)를 호출하는 경우는 없다.
```

NULL은 보통 0 아니면 long type의 0으로 표현되는데(컴파일러마다 다르다), 만약 의도한 것이 void f(void*)에 NULL pointer를 넘겨서 처리하는 것이었다면 f(NULL); 은 의도와는 다르게 호출된 것이다.
그래서 c++98 까지는 정수 타입과 pointer를 오버로딩하는 것을 권장하지 않았다. 그리고 nullptr을 도입함으로써 이러한 문제를 해결할 수 있게 되었다. 그런데 "정수타입과 pointer를 오버로딩하는 것을 권장하지 않는다"라는 법칙은 c++11에서도 유효하다. 왜냐하면.. 0과 NULL을 nullptr 대용으로 사용하는 개발자가 없다고 단정할 수 없기 때문이다.

### 장점
nullptr의 장점은 이것이 정수 형식이 아니라는 점이다. 사실 그렇다고 포인터 형식도 아니다. nullptr은 모든 형식의 포인터라고 생각하면 된다.
nullptr의 실제 형식은 std::nulpptr_t인데 std::nullptr_t 자체는 다시 "nullptr의 형식" 으로 정의 된다. std::nullptr_t는 모든 raw pointer 형식으로 암묵적으로 변환되며, 이 덕분에 nullptr은 마치 모든 형식의 포인터 처럼 행동한다.

``` cpp
void f(int); 
void f(bool);
void f(void*);

f(nullptr); //이제는 f(void*) 가 호출이 된다. 
```

이뿐만 아니라 코드의 명확성도 올려준다.

``` cpp
auto result = findRecord( x, y, z );
if(result == 0) {
... 
}
```
이 코드를 보면 auto 로 result를 받고있다. findRecord함수를 직접 타고 들어가보면 물론 반환 타입을 알 수 있다.
하지만 코드만 보고서는 result 타입이 정수타입인지 포인터 타입인지 명확하게 알 수 없다. 따라서 이런 경우

``` cpp
auto result = findRecord( x, y, z );
if(result == nullptr) {
... 
}
```
이렇게 코드를 고친다면 result 타입은 포인터형식임이 명확해 진다.


또한 템플릿 함수에서도 장점을 들낸다
``` cpp 
//이 함수들은 적절한 뮤텍스를 잠그고 호출
int f1(std::shared_ptr<Widget> spw);
double f2(std::unique_ptr<Widget> upw);
bool f3(Widget* pw);
```
이러한 함수들이 있다고 해보자.  그리고 이들을 호출하는 코드가 존재한다고 해보자.

``` cpp
std::mutex f1m, f2m, f3m; //f1,f2,f3을 위한 mutex
// C++ 11 방식의 typedef. item 9 참고
using MuxGuard = std::lock_guard<std::mutex>;
...
{
     MuxGuard g(f1m); //f1용 뮤텍스를 잠근다  
     auto result = f1(0); //0(null pointer)f1로 전달
}
//mutex 락 해제
{
     MuxGuard g(f2m); //f2용 뮤텍스를 잠근다  
     auto result = f2(NULL); // NULL(null pointer) f2로 전달
}
//mutex 락 해제
{
     MuxGuard g(f3m); //f3용 뮤텍스를 잠근다
     auto result = f3(nullptr); // nullptr f3으로 전달
} //mutex 락 해제
```

위의 코드를 보고 ,처음 2개의 f1,f2함수의 호출이 된다는 것에 의의를 두자. 하지만 nullptr을 사용하지 않은것은 가슴 아픈 일이다. 위와 같이 패턴(락, 호출, 락해제)이 존재하므로 이를 템플릿화하면 효율적이다.

``` cpp
//C++ 11 스타일
template<typename FuncType, typename MuxType, typename PtrType>
auto lockAndCall(FuncType func, MuxType& mutex, PtrType ptr) -> decltype(func(ptr)) {
     MuxGuard g(mutex);
     return func(ptr);
}

//C++ 14 스타일
template<typename FuncType, typename MuxType, typename PtrType>
decltype(auto) lockAndCall(FuncType func, MuxType& mutex, PtrType ptr) {
     MuxGuard g(mutex);
     return func(ptr);
}

auto result1 = lockAndCall(f1, f1m, 0); //오류
auto result2 = lockAndCall(f2, f2m, NULL); //오류
auto result3 = lockAndCall(f3, f3m, nullptr); // 정상 호출
```

이때 두 함수는 호출 되지 않는다 왜냐하면 f1,f2에서 각각 전달된 0과 NULL은 f1, f2함수의 시그니쳐인 shared_ptr<Widget>, unique_ptr<Widget>과 호환되지 않기 때문이다.
즉 정리하면 템플릿 형식 연역이 0과 NULL을 틀린형식으로 연역한다는 사실을 알고, nullptr을 지정하여 애매하게 함수가 호출되는 경우를 방지할 수 있다.(템플릿에서 0과 NULL은 포인터 형식이 아니다! 라고 알려주는 명확성과 더불어 nullptr 가독성 두마리의 토끼를 잡을 수 있음)

 





