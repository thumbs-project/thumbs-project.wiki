# 속성
엄즈의 속성은 3가지가 있다.
- 배고픔(satiety)
- 청결(cleanliness)
- 애정(affection)

## 1\. 배고픔(satiety)

5분당 감소율 : y = -1
### 유저의 행동(event)
먹이주기(feed) : +30
### 상태(status)
status | range
-------|------
full   | -100 ~ -51
normal | -50 ~ 50
hungry | 50 ~ 100

## 2\. 청결(cleanliness)
5분당 감소율 : y = -1
### 유저의 행동(event)
씻기기(wash) : +30
### 상태(status)
status | range
-------|------
dirty  | -100 ~ -51
normal | -50 ~ 50
clean  | 50 ~ 100

## 3\. 애정(affection)
5분당 감소율 : -1
### 유저의 행동(event)
쓰다듬기(touch) : +30
### 상태(status)
status | range
-------|------
hate   | -100 ~ -51
normal | -50 ~ 50
love   | 50 ~ 100
