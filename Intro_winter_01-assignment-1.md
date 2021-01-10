# 인트로 팀 겨울 학기 과제 1

### 1. 어떤 벡터가 주어졌을 때 L2 norm을 구하는 함수 get_L2_norm()을 작성하세요  
- **매개변수** : 1차원 벡터 (np.array)  
- **반환값** : 인자로 주어진 벡터의 L2 Norm값 (number)

**What is norm?**  
벡터의 크기 혹은 길이를 측정하는 방법을 의미한다.  
```python
X = ([[2], [3]]) ## 예시 1  
y = ([[4], [-3], [-7], [0]]) ## 예시 2
```
1. L1 norm  
벡터 모든 성분의 절대값을 더하는 것을 의미한다.  
X의 L1 norm = |2| + |3| = 5  
2. L2 norm
출발점에서 도착점까지 거리를 직선거리로 측정하는 것을 의미한다.  
x의 L2 norm = √(2)² + (3)² = √13  
3. L∞ norm
벡터 성분들의 절대값 중에서 가장 큰 값으로 계산되는 것을 의미한다.  
y의 L∞ norm = |-7| = 7  

norm의 기본 조건으로는..  
1) ∥x∥ ≥ 0이고, x = 0일 때만 ∥x∥ = 0 이다.  
2) ∥ax∥ = |a|∥x∥  
3) ∥x + y∥ ≤ ∥x∥ + ∥y∥  

**나의 해결방법**  
```python
def get_L2_norm(x):
    result = 0
    for i in x:
        result += i ** 2
    return np.sqrt(result)
```

**1번 느낀점**  
*l2 norm은 우리가 흔히 아는 직사각형의 대각선 길이를 구하는 식이었다. 그 식을 활용해서 l2 norm을 도출하는 함수를 작성해보았다.*


### 2. 어떤 행렬이 singular matrix인지 확인하는 함수 is_singular()를 작성하세요  
- **매개변수** : 2차원 벡터(np.array)  
- **반환값** : 인자로 주어진 벡터가 singular하면 True, non-singular하면 False를 반환

**What is singular matrix?**  
역행렬이 존재하는 행렬을 가역행렬(Invertible matrix)이라고 하며 역행렬이 존재하지 않는 행렬을 특이행렬(Singlular matrix)라고 한다.  
판별식이 0인 경우 특이행렬이라고 할 수 있다.  

**나의 해결방법**  
```python
def is_singular(y):
    if np.linalg.det(y) == 0:
        result = True
    else:
        result = False
    return result
```

**2번 느낀점**  
*singular matrix를 잘 이해했는 지 모르겠지만 일단 행렬식 배웠던 것을 활용하여 함수를 작성해보았다.*