Weapon은 추상적인 개념의 무기이며, Weapon을 상속 받아 하위 카테고리의 무기 클래스들을 작성한다.

## 클래스 구조도

- Ranged Weapon : 원거리 무기
> - Gun : 총기
> - Bow : 활

- Melee Weapon : 근접 무기
- Throwing Weapon : 투척 무기


## 클래스 설계

### public class Gun

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|private|string|gunType|무기 유형|
|private|string|name|무기 이름|
|private|Vector2|recoil|수평반동과 수직반동|
|private|float|effectiveDistance|유효 사거리|
|private|int|rateOfFire|연사 속도|
|private|int|firingMode|단발과 연사|
|private|float|muzzleVelocity|탄속|
|private|float|Ergonomics|인체공학 : 조준 속도|

### public class MeleeWeapon

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|private|string|meleeType|무기 유형|
|private|string|name|무기 이름|
|private|float|effectiveDistance|유효 사거리|
|private|float|rateOfAttack|공격 속도|
|

### public class RangedWeapon
