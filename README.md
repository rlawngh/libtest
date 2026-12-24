# libtest

정적 라이브러리와 동적 라이브러리의 차이를 작은 예제로 확인하는 레포.

- `greet.cpp`: 라이브러리가 될 코드. `greet()` 함수가 있다.
- `main.cpp`: `greet()`를 불러 쓰는 프로그램.

## 컴파일과 링크

- **컴파일** (`g++ -c`): `.cpp` 하나를 기계어 조각(`.o`)으로 바꾼다. 다른 파일에 있는 함수는 빈칸으로 남는다.
- **링크**: 조각들을 합치면서 빈칸을 채운다. 못 채우면 `undefined reference` 오류가 난다.

```sh
g++ -c main.cpp -o main.o
g++ main.o -o prog_fail      # 실패: undefined reference to `greet()'
```

## 정적과 동적의 차이

| | 정적 (`.a`) | 동적 (`.so`) |
|---|---|---|
| 실행 파일에 들어가는 것 | 함수 코드 | 라이브러리 이름 |
| 코드를 가져오는 시점 | 빌드할 때 | 실행할 때 |
| 라이브러리를 고치면 | 다시 링크해야 반영 | 다음 실행부터 반영 |
| 실행할 때 라이브러리가 없으면 | 실행됨 | 실행 안 됨 |

## 실습

### 1. 두 방식으로 빌드

```sh
g++ -c main.cpp -o main.o

# 정적: greet()의 코드를 실행 파일에 복사
g++ -c greet.cpp -o greet.o
ar rcs libgreet.a greet.o
g++ main.o libgreet.a -o prog_static

# 동적: 실행 파일에 "./libgreet.so"라는 이름만 기록
g++ -shared -fPIC greet.cpp -o libgreet.so
g++ main.o ./libgreet.so -o prog_shared
```

둘 다 `hello 2`를 출력한다.

### 2. 라이브러리만 바꾸기

`greet.cpp`의 `hello 2`를 `hello 3`으로 고치고 라이브러리만 다시 만든다.

```sh
g++ -c greet.cpp -o greet.o
ar rcs libgreet.a greet.o
g++ -shared -fPIC greet.cpp -o libgreet.so

./prog_static      # hello 2  (예전에 복사한 코드)
./prog_shared      # hello 3  (실행할 때 새 라이브러리를 읽음)
```

### 3. 실행 파일 들여다보기

```sh
nm -C prog_static | grep 'greet()'     # T: 코드가 안에 있다
nm -C prog_shared | grep 'greet()'     # U: 코드가 안에 없다
readelf -d prog_shared | grep NEEDED   # 적혀 있는 라이브러리 이름
ldd prog_shared                        # 그 라이브러리가 지금 찾아지는지
```

### 4. 라이브러리 지우기

```sh
rm libgreet.a libgreet.so
./prog_static      # 실행됨
./prog_shared      # error while loading shared libraries
```

## `.o`를 바로 쓰지 않고 `.a`로 묶는 이유

`g++ main.o greet.o`로 링크해도 된다. `.a`는 `.o`들을 한 파일로 묶은 것이다 (`ar t libgreet.a`로 내용 확인).

- 파일이 많아져도 `.a` 하나만 넘기면 된다.
- `.o`를 나열하면 전부 들어가지만, `.a`에서는 빈칸을 채우는 데 필요한 `.o`만 들어간다.

```sh
echo 'void unused() {}' > unused.cpp
g++ -c greet.cpp -o greet.o
g++ -c unused.cpp -o unused.o
ar rcs libboth.a greet.o unused.o

g++ main.o greet.o unused.o -o prog_o
g++ main.o libboth.a -o prog_a

nm -C prog_o | grep 'unused()'     # 있음
nm -C prog_a | grep 'unused()'     # 없음
```

## CMake로 쓰면

```cmake
add_library(greet STATIC greet.cpp)            # libgreet.a 만들기 (동적이면 SHARED)
add_executable(prog main.cpp)                  # main.cpp로 prog 만들기
target_link_libraries(prog PRIVATE greet)      # prog에 greet 링크
```

```sh
cmake -S . -B build      # 준비: CMakeLists.txt를 읽고 build/에 Makefile 생성
cmake --build build      # 실제 컴파일과 링크
```

이 레포에는 `CMakeLists.txt`가 없다. 위의 `g++`, `ar` 명령을 CMake에서는 이렇게 적는다는 참고용이다.
