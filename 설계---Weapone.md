Weapon은 추상적인 개념의 무기이며, Weapon을 상속 받아 하위 카테고리의 무기 클래스들을 작성한다.

## 클래스 구조도

- Ranged Weapon : 원거리 무기
> - Gun : 총기
> - Bow : 활

- Melee Weapon : 근접 무기
- Throwing Weapon : 투척 무기


## 클래스 설계

### public abstract class Weapon

|Access Modifier|Data Type|Variable Name|
|---|---|---|
|private|string|name|
|
