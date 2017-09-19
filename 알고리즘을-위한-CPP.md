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
- 벡터에서 index 를 확인하고 싶을 때 
```cpp
int index = iterator - myvector.begin();
```
- 코드 참고 : https://stackoverflow.com/questions/409348/iteration-over-stdvector-unsigned-vs-signed-index-variable
- 코드 스타일 참고 : https://stackoverflow.com/questions/12702561/iterate-through-a-c-vector-using-a-for-loop
- 벡터 인덱스 참고 : http://www.cplusplus.com/forum/general/71342/ 

## vector 로 2D 배열
```cpp
vector< vector<int> > matrix(N+1,vector<int>(N+1));
```
2d vector 를 넘기는 방법은 여러가지가 있지만, reference(참조자) 라는 개념을 이용하여 구현했다. 
```cpp
//메인함수
catchMaxflies(matrix, M);
```

```cpp
//catchMaxflies 함수
void catchMaxflies(vector<vector<int> > &matrix, int M){ }
```
- vector 에 초깃값 설정하기
```cpp
vector<bool> myVector(N ,false);
```
## string 뒤에 char 추가하는 법
```cpp
str.push_back((char)something);
//또는
str += (char)something;
```

## cout 으로 formatting (반올림) 하기
```cpp
cout.precision(2); //소수 셋째자리에서 반올림 (두번째 자리까지만 출력) 
```
- 참고 : http://repilria.tistory.com/243

## 정렬하기
- STL library : algorithm 을 사용하자.
- 오름차순으로 정렬하는 방법
```cpp
int N;
int arr[N];
cin >> N;
int arr[N];
sort(arr, arr+N);
```
- 내림차순으로 정렬을 하고 싶다, 또는 특정 기준에 의해서 정렬을 하고 싶다면
- 1.  cmp 함수를 넣는다 (반환값이 true/false 인 function을 넣어주면된다)
```cpp 
bool myFunc(int a, int b){
    return a > b;
}
///...main() 
sort(arr, arr+N, myfunc);
```
- 2. 또다른 방법 : STL 을 적극적으로 활용하면
```cpp
#include <functional>
sort(arr, arr+N, greater<int>());
```

***
알고리즘은 기본이다. 알고리즘은 생활이다. 