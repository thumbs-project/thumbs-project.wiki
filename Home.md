# 상태 (Condition)
엄즈의 상태은 4가지가 있다.
- 애정(affection)
- 건강(health)
- 위생(hygiene)
- 허기(satiety)

## 1\. 애정(affection)
### 1) 감소량
- 10초당 1감소

### 2) label
status | range
-------|------
low    | 0 ~ 29
normal | 30 ~ 69
high   | 70 ~ 100

## 2\. 건강(health)
### 1) 감소량
추후 추가 예정    
랜덤으로 질병을 생성하여 건강을 감소 시킬 계획

### 2) label
status | range
-------|------
low    | 0 ~ 29
normal | 30 ~ 69
high   | 70 ~ 100

## 3\. 위생(hygiene)
### 1) 감소량
- 10초당 1감소

### 2) label
status | range
-------|------
low    | 0 ~ 29
normal | 30 ~ 69
high   | 70 ~ 100

## 4\. 허기(satiety)
### 1) 감소량
- 10초당 1감소

### 2) label
status | range
-------|------
low    | 0 ~ 29
normal | 30 ~ 69
high   | 70 ~ 100


# 행동 (Action)
행동은 다음의 8가지가 있다.
유저가 할 수 있는 행동 4가지 (1 ~ 4번)
개발자가 앱을 테스트 할 때 사용할 수 있는 행동 4가지 (5 ~ 8번)

## 1\. TOUCH
### 1) 변화량
affection : 5 ~ 15의 랜덤 값 증가

## 2\. CURE
### 1) 변화량
health : 5 ~ 15의 랜덤 값 증가

## 3\. CLEAN
### 1) 변화량
hygiene : 5 ~ 15의 랜덤 값 증가

## 4\. EAT
### 1) 변화량
satiety : 5 ~ 15의 랜덤 값 증가

## 5\. UNDO_TOUCH
### 1) 변화량
affection : 10 감소

## 6\. UNDO_CURE
### 1) 변화량
health : 10 감소

## 7\. UNDO_CLEAN
### 1) 변화량
hygiene : 10 감소

## 8\. UNDO_EAT
### 1) 변화량
satiety : 10 감소