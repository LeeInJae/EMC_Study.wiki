![1](https://user-images.githubusercontent.com/3889227/28886688-54c265be-77f5-11e7-9934-cafb04648860.jpg)
### const auto&&의 효용성
const auto&& 는 오른값 참조를 받는 것인데, 이때 효용성에서 의문이 든다.
const auto&&를 사용하여 예를들면 이동생성자에서, 해당 데이터를 이동 시키고 난뒤 nullptr을 통해서 셋팅을 해주어야 하는데
const auto&& 이기때문에 불가능하다.
간단하게는 임시값(객체)에 대해서 던져 줄테니 이걸 이용해서 복사를하든 이동을 하든 알아서 해라라는 뜻과 같다.

![2](https://user-images.githubusercontent.com/3889227/28886725-6cb63b8c-77f5-11e7-9673-fcae8f0116ec.jpg)
### library 추가
보통 library는 header 와 lib file로 구성이된다
header는 library에서 사용할 수 있는 기능(메서드) 들의 명세이고 lib은 그 명세들이 구현되어있는 source를 binary화 한 것이다. (그런데 header에 구현까지 해버리는 library도 존재한다)
따라서 library를 추가하는 방법은
- 추가 종속성에서 해당 library의 header directory를 추가하고, path에 lib directory를 추가하면된다.
- windows 에서는 lib, dll 이 있으며 linux에는 so 가 대표적이다(shared object)
- windows 에서는 VS에서 추가종속성 및 환경변수(path)설정을 해주면 되고, linux 에서는 scons에서 path를 추가해주면 된다.
- library 를 추가해서 특정 기능 funca()를 사용한다고 했을때 이는 compile 단계에서 funca()가 header에 있는지 먼저 파악하게 되며
실행(런타임)시에는 lib를 통해 확인하게 된다. 만약에 lib가 제대로 빌드되어있지 않다면 linking 에러가 발생한다.