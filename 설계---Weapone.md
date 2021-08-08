Weapon은 추상적인 개념의 무기이며, Weapon을 상속 받아 하위 카테고리의 무기 클래스들을 작성한다.

## 클래스 구조도

- Ranged Weapon : 원거리 무기
> - Gun : 총기
> - Bow : 활

- Melee Weapon : 근접 무기
- Throwing Weapon : 투척 무기

- 


## 클래스 설계

### public class Weapon

### public class MeleeWeapon : Weapon

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|private|string|meleeType|근접무기 유형|
|private|string|name|근접무기 이름|
|private|float|effectiveDistance|유효 사거리|
|private|float|rateOfAttack|공격 속도|
|private|float|Damage|공격력|

### public class RangedWeapon : Weapon

### public enum AmmoType
|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|public|int|Bullet|총알|
|public|int|Arrow|화살|
|public|int|Slingshot|구슬탄|

### public class Ammo

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|private|AmmoType|type|탄약 유형|
|private|string|name|탄약 이름|
|private|float|projectileSpeed|투사체 속도|
|private|float|damage|공격력|

### public class Bow

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|private|string|type|활 유형|
|private|string|name|활 이름|
|private|float|effectiveDistance|유효 사거리|
|private|float|rateOfFire|연사 속도|
|private|float|Ergonomics|인체공학 : 조준 속도|
|private|Ammo|ammo|화살|
|private|float|muzzleVelocity|포구 속도 : 최종 발사체의 속도|
|private|int|numberOfAmmo|총 가진 화살 수|
|private|int|maxiumAmmo|최대 화살 수|

### public enum GunType

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|public|int|Assert Rifle|돌격 소총|
|public|int|Light Machine Gun|경기관총|
|public|int|Light Machine Gun|경기관총|
|public|int|Light Machine Gun|경기관총|
|public|int|Light Machine Gun|경기관총|

### public enum FireType

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|public|int|Raycast|히트 스캔|
|public|int|Projectile|투사체|

### public enum FiringMode

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|public|int|Single|단발|
|public|int|FullAuto|연사|

### public class Gun

|Access Modifier|Data Type|Variable Name|Description|
|---|---|---|---|
|private|string|gunType|총기 유형|
|private|FireType|fireType|발사 유형|
|private|string|name|총기 이름|
|private|Vector2|recoil|수평반동과 수직반동|
|private|float|effectiveDistance|유효 사거리|
|private|float|rateOfFire|연사 속도|
|private|FiringMode|firingMode|단발과 연사|
|private|float|muzzleVelocity|포구 속도 : 발사체가 총구의 포구를 떠나는 순간의 속도, 즉 최종 발사체의 속도|
|private|float|Ergonomics|인체공학 : 조준 속도|
|private|float|reloadTime|재장선 시간|
|private|Ammo|ammo|탄약|
|private|int|ammoPerFire|탄약 발사 갯수|
|private|int|numberOfAmmoInMagazine|탄창에 있는 탄 수|
|private|int|magazineSize|탄창 크기|
|private|int|numberOfAmmo|총 가진 탄약 수|
|private|int|maximumOfAmmo|최대 탄약 수|



