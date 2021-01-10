# jupyter notebook과 Numpy

## Jupyter Notebook

정의 : 파이썬 코드를 작성하고 공유를 하기 위한 개발 도구로, 줄 글과 파이썬 코드를 함께 담을 수 있는 도구로서 사용
Window 사용자는 '명령 프롬프터' Mac, Linux 사용자는 '터미널'을 이용하여 컴퓨터에 명령을 내린다. 명령을 통해 Jupyter notebook, pandas 등 다양한 library 설치하고 다양한 환경을 설정할 수 있다.

**명령프롬프터 간단 사용방법 - Window 사용자 기준**
- 현재 디렉토리에 있는 모든 파일을 알 수 있는 명령어  
>>> dir
- 디렉토리 이동  
>>> cd  
>>> cd ..
- 새로운 디렉토리 생성  
>>> mkdir
  
### 1. Jupyter Notebook을 설치하고 실행하기   
1. Jupyter notebook을 사용하기 위해서 python이 필수로 설치되어야 한다.  
*환경변수 때문에 파이썬 설치가 확인이 안되는 경우가 있는데, 이는 컴퓨터 사양마다 해결방법이 다르기 때문에 검색을 통해 각자 컴퓨터 사양에 맞는 해결방법을 찾는 수밖에 없다.*  
2. 명령프롬프트에서 pip(파이썬에서 모듈 관리해주는 것)를 사용하여 Jupyter Notebook 설치하기  
- 현재 깔려있는 library 확인  
>>> pip list  
- jupyter notebook 설치하기  
>>> pip install jupyter  
- jupyter notebook 가동하기  
>>> jupyter notebook
3. jupyter notebook 실행하기  
오른쪽에 있는 New 버튼을 클릭 후 파이썬3 선택하기  

### 2. Jupyter Notebook 이용하기  
- 두 가지 모드  
    - 입력 모드 (enter - 초록색 테두리): 실제로 그 셀에 입력 가능한 모드    
    - 명령 모드 (ESC - 파란색 테두리): 셀과 셀 사이의 명령을 내려줄 수 있는 모드  
- 두 가지 셀 모드  
    - Code Cell (y): python3를 실행할 수 있는 Cell로 Cell의 왼쪽 숫자는 코드를 실행한 순서  
    - Markdown Cell (m): Markdown을 작성할 수 있는 Cell    
- 명령모드에서 Cell 추가하기  
    - 현재 Cell에서 새로운 Cell 위에 추가 (A)  
    - 현재 Cell에서 새로운 Cell 아래에 추가 (B)  
- 명령모드에서 Cell 삭제하기  
    - 필요없는 Cell 삭제 (dd)  
- Cell 실행하기  
    - 현재 Cell 실행 (Ctrl + Enter)   
    - 현재 Cell 실행 및 다음 Cell로 넘어가기 (Shift + Enter)  
  
### 3. Markdown 이용하기  
마크다운이란 일반 텍스트로 서식이 있는 문서를 작성하는 방법  
- (#) 헤더로 '#'의 개수에 따라 헤더의 크기를 구별할 수 있다. 또한 '#'을 작성한 이후 띄어써야 헤더로 역할을 할 수 있다.  
- (* ... *, _ ... _) 이탤릭체를 만들어주는 것으로 다만 줄바꿈을 하기 위해서 띄어쓰기를 두번 해주고 엔터를 쳐야 줄바꿈을 인식한다.  
- (** ... **, __ ... __) 볼드체를 만들어준다.  
- (~ ... ~) 취소선을 만들어 준다.  
- (* ..., - ...) 순서없는 리스트를 만들어준다.   
- (1 ...) 순서있는 리스트를 만들어준다. 가장 첫 번째 순서를 기준을 따라서 리스트가 나열된다.  

## Numpy

Numpy란?
숫자 계산을 위해 많이 사용되는 파이썬 library로 속도가 느린 파이썬에서 연산을 빠르게 처리하기 위해서 구현된 library이다.

### 1. 명령프롬프터 환경에서 Numpy 설치하기
pip install numpy  

### 2. jupyter notebook 환경에서 Numpy 모듈 불러오기  
import numpy as np  

### 3. Numpy.array  
arr = np.array([[1, 3, 3], [4, 5, 6], [7, 8, 9]])  

### 4. Numpy 차원
arr.shape  

## Numpy로 연산하기

**시작하기 전 기초 개념**  
- **Scalar** : 한 개의 수만으로 기술되는 물리량으로 크기만을 갖는다.
- **Vector** : 크기와 방향성을 갖는 물리량을 나타낼 때 사용한다.
- **Matrix** : 수 또는 문자를 직사각형 모양으로 배열하여 괄호로 묶어놓은 것을 의미하며 행렬이라고 한다.

### 1. Vector와 Scalar 사이의 연산  
벡터의 각 원소에 대해서 연산을 진행 

```python
x = np.array([1, 2, 3])
c = 5
print("더하기 : {}".format(x + c))
print("빼기 : {}".format(x - c))
print("곱하기 : {}".format(x * c))
print("나누기 : {}".format(x / c))
```
### 2. Vector와 Vector 사이의 연산  
벡터와 같은 인덱스끼리 연산이 진행  
```python
y = np.array([1, 3, 5])
z = np.array([2, 9, 20])
print("더하기 : {}".format(y + z))
print("빼기 : {}".format(y - z))
print("곱하기 : {}".format(y * z))
print("나누기 : {}".format(y / z))
```

### 3. Array의 Indexing
파이썬의 리스트와 유사하게 진행된다.  
```python
W = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print(W[0, 0])
print(W[2, 3])
```

### 4. Array의 Slicing  
파이썬의 리스트와 유사하게 진행된다.  
```python
W = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print(W[0:2, 1:3])
```

### 5. Array의 Broadcasting
Numpy가 연산을 진행하는 특수한 방법으로 같은 Type의 데이터에만 연산 적용이 가능하다.    
1. M X N, M X 1  
```python
a = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
x = np.array([0, 1, 0])
x = x[:, None] ## x를 전치
print(a + x)
```
2. M X N, 1 X N  
```python
a = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
y = np.array([0, 1, -1])
print(a * y)
```
2. M X 1, 1 X N  
```python
t = np.array([1, 2, 3])
u = np.array([2, 0, -2])
t = t[:, None]
print(t + u)
```

## Numpy와 선형대수학  

### 1. 영벡터(영행렬)  
원소가 모두 0인 벡터(행렬)  
np.zeros(dim)을 통해 생성하는데, dim은 값 혹은 튜플 형태여야 한다.

### 2. 일벡터(일행렬)   
원소가 모두 1인 벡터(행렬)  
np.ones(dim)을 통해 생성하는데, dim은 값 혹은 튜플 형태여야 한다.  

### 3. 대각행렬  
Main diagonal을 제외한 성분이 0인 행렬  
np.diag(main_diagonal)을 통해 생성한다.  

### 4. 항등행렬  
Main diagonal이 1인 대각행렬  
np.eye()를 통해 생성한다.  
기본 데이터 타입은 float이지만 데이터 타입을 정해줄 수 있다.
  
### 5. 행렬곱  
행렬간의 곱연산
np.dot() or @를 사용하여 생성한다.  

### 6. 트레이스  
Main diagonal의 합  
np.trace()를 사용하여 생성한다.  

### 7. 행렬식  
행렬을 대표하는 값들 중 하나로, 선형 변환에서 어떤 벡터의 스케일링 척도이다. 즉 어떤 행렬에 있어서 선형 변환을 했을 때 얼마나 원벡터가 변하는가에 대해 구하는 것이다.  
np.linalg.det()으로 계산된다.  

### 8. 역행렬  
행렬 A에 대해 AB = BA = I(항등행렬)를 만족하는 행렬 B = A^-1  
np.linalg.inv()으로 계산된다.  

### 9. 고유값과 고유벡터(eigenvalue and eigenvector)  
정방행렬(nxn) A에 대해 $Ax = \lambda x$를 만족하는 상수 $\lambda$와 x를 각각 고유값과 고유벡터라고 한다.   
np.linalg.eig()으로 계산된다.  