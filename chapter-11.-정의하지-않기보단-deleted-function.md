C++에서는 정의하지 않아도 생성되는 함수들이 있다. 대표적으로 생성자와 소멸자가 있다. 가끔은 이렇게 자동으로 생성되는 함수 때문에 문제가 되는 경우가 있다.
C++98 에서는 이러한 문제를 예방하기 위해서 자동 생성하는 함수를 못쓰게 하는 방법이 있었는데, 그것은 priavte:으로 선언하고, 정의는 하지 않는 방법을 사용한다.
그러나 C++11 에서는 이러한 방식 보다 다 나은 방식을 제공한다 바로 = delete 를 쓰는 방법을 제공한다. 그 함수에 대해서 지워진 함수로 인식하게 만드는 것이다.
다음과 같이 만들면 된다.

``` cpp     
class AA {
public:
       AA() {};
       AA(const AA& a) = delete;     //복사 생성자에 대해서 삭제된 함수 표시를 하여, 복사 생성자를 사용할 수 없게 만듦(복사를 하지 못하게 만들때 사용)
       AA& operator = (const AA&) = delete; //복사 대입 연산자를 삭제된 함수 표시하여, 복사 대입 연산이 일어나지 않게 만듦(복사를 하지 못하게 만들때 사용)
       ~AA() {};
};
int main(void)
{
       AA a;
       AA b(a);     //compile error, 복사생성자는 삭제된 함수로 인식
       AA b = a;    //compile error, 복사생성자는 삭제된 함수로 인식
       AA c;
       a = c;, //compile error 대입 연산자는 삭제된 함수로 인식
       getchar();
       return 0;
}
```

delete 키워드의 장점은 이미 컴파일 시간에 해당 함수가 삭제된 함수라고 명시적으로 표기해준다는 것이다.
또한 이러한 delete 함수는 public에 놓는 것이 좋다. 그 이유는 컴파일러는 해당 함수의 선언, 정의 보다 접근성에 대한 처리를 먼저 진행한다.
호출하는 못하는 함수일지라도 일단 private에 있어서 호출하지 못한다고 생각할 수 있기 때문이다. 따라서 public 에 두고, 이 함수는 삭제된 함수여서 호출을 못한다고 명시적으로 알릴 수 있다.



### delete 키워드는 어떤 함수에서도 쓸 수 있다.

``` cpp
class AA {
public:
       AA() {};
       AA(const AA& a) = delete;
       AA& operator = (const AA&) = delete;
       ~AA() {};
public:
       void func1(int a) {};
       void func1(double a) = delete; //overloading 된 함수에서 해당 타입의 인자를 받는 함수를 삭제
       void func1(char a) = delete;//overloading 된 함수에서 해당 타입의 인자를 받는 함수를 삭제
       void func1(float a) = delete;//overloading 된 함수에서 해당 타입의 인자를 받는 함수를 삭제
};
int main(void)
{
       AA a;
       a.func1(10); //void func1(int a) 호출
       a.func1(0.5); //double이나 float 함수 인자에 대한 함수를 delete 처리했기 때문에, 해당 타입을 받을 수 있는 func1 함수는 없음(컴파일 에러)
       getchar();
       return 0;
}
```

템플릿 함수에서도 쓸 수 있다.

``` cpp
class AA {
public:
       AA() {};
       AA(const AA& a) = delete;
       AA& operator = (const AA&) = delete;
       ~AA() {};
public:
       template<typename T>
       T sum(T a, T b) {
              return a + b;
       }
       template<>
       double sum(double a, double b) = delete;
};
int main(void)
{
       AA a;
       cout << a.sum(13, 14) << endl;
       cout << a.sum(13.0, 14.0) << endl; //compile error : template 특수화에서 해당 함수를 delete 시켜버림
       getchar();
       return 0;
}
```



