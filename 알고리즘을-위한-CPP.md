## endl 을 사용하지 말자
endl 은 버퍼를 비우는 역할을 하기 때문에 단지 줄바꿈(newline)을 위해서 endl 을 사용하지는 말 것. 대신 `"\n"` 또는 `'\n'` 을 사용하자
```cpp
cout << "Hello world" << endl; (:x:)
cout << "Hello world" << "\n"; (:o:)
```

```
The only difference is that std::endl flushes the output buffer, and '\n' doesn't. If you don't want the buffer flushed frequently, use '\n'. If you do (for example, if you want to get all the output, and the program is unstable), use std::endl.
```
- 설명 참고 : https://github.com/garyGitgit/mywiki/wiki/_new

## vector 의 loop : 벡터를 for loop 처럼 사용하고 싶을 때.
iterator 를 사용하는 것이 코드의 유연성을 높여준다. 
```cpp
#include <iostream>
#include <vector>
using namespace std;
int main(int argc, const char * argv[]) {
    vector<int> groups;
    groups.push_back(1);
    groups.push_back(2);
    groups.push_back(3);
    
    //1,2,3 을 출력한다
    for(vector<int>::iterator it = groups.begin(); it != groups.end(); ++it) {
        cout << (*it) << "\n";
    }
    return 0;
}
```
- 코드 참고 : https://stackoverflow.com/questions/409348/iteration-over-stdvector-unsigned-vs-signed-index-variable
- 코드 스타일 참고 : https://stackoverflow.com/questions/12702561/iterate-through-a-c-vector-using-a-for-loop

## vector 로 2D 배열 선언하기 
```cpp
vector< vector<int> > matrix(N+1,vector<int>(N+1));
```
***
알고리즘은 기본이다