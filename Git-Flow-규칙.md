본 문서는 Project-Animal-FPS의 Git flow 규칙을 요약하며, 각 규칙에 대한 설명을 소개합니다. Git flow의 기본적인 배경은 [Vicent Driessen](https://nvie.com/posts/a-successful-git-branching-model/)이 제안한 git 브랜치 전략이다. 

- Master : 정식 배포되는 버전이 있는 곳이다. 지난 배포판 버전의 소스코드는 태그를 통해 이력을 빠르게 찾아갈 수 있다. Master 브랜치는 정식 배포되는 만큼 안정성에 충분한 검증된 코드만 있다.

- Develop : 모든 개발의 시작지점이며 합쳐지는 곳이다. 버그 수정 및 새로운 기능을 추가하기 위한 지점이다. Pull Request를 통해 개선된 기능이나 버그들을 Develop에서 합병하게 된다.

- Feature : Develop에서 나온 브랜치로 새로운 기능 개발이나 버그 수정을 위한 곳이다. Feature에서 작업된 결과물은 최종적으로 Develop에 병합된다.

- Experimental : Develop에서 나온 브랜치로 새로운 기능 개발을 한다. Feature와는 다르게, Develop으로 합병되지 않으며, 기술 테스팅 및 Feature 개발 전 실험적인 코드를 작성하는 곳이다.

- Release : 정기적으로 성능 개선, 기능 추가, 버그 수정을 반영하여 출시되는 곳이다. Release 브렌치에서 QA 테스트를 진행하며 버그가 발견되면 Release와 Develop 모두에서 적용된다.


