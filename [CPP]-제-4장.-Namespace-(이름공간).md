## namespace 이 등장한 배경?
삼성, Apple, Google 이 같은 프로젝트를 하고 있는데, 각자 개발한 모듈을 합치려 한다. 이 때, 각자 만든 모듈에 있는 함수 이름이나 변수 이름이 겹치는 바람에 누구 하나는 이름을 바꿔야하는 문제가 발생한다. (시간이 빠듯한 회사에서 이렇게 한 번 더 작업을 하게 되면 발생하는 손실이란...) 이 점을 극복하기 위해서 namespace 라는 개념을 도입하게 되었다. 
## namespace 이란?
프로젝트에 사용되는 함수나 변수들을 한번에 관리하는 것이 아니라, 독립적인 공간에서 관리할 수 있도록 하고, 그 공간을 namespace 라고 부른다. 예를 들어, 같은 아파트라고 해도 철수가 여러 명 있을 수 있다. K 아파트에 가서 "철수야!" 라고 하면 철수가 여러 명이 나올 것을 대비하여, 철수들을 독립적인 공간인 아파트 호수로 관리하고 철수를 부를 때 "202호 철수야!" 라고 부르면 충돌을 방지할 수 있다. 사용 예제는 아래와 같다.
```cpp
#include <iostream>
#include <string>
using namespace std;

//201호
namespace Number201{
    string name = "철수";
}
//202호
namespace Number202{
    string name = "철수";
}

int main(int argc, const char * argv[]) {
    //202호 철수야!
    cout << Number202::name << "야!";
    return 0;
}
```
