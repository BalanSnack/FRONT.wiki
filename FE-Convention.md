## 코드 컨벤션
- ES Lint 설정

  ```
  module.exports = {
    singleQuote: false, /** ("") ('') 선택*/
    trailingComma: 'all', // 객체의 마지막 값 뒤에 콤마 붙일지
    printWidth: 100, /** 글자 수 넘어가면 줄 바꿈하는 기준인 듯*/
    semi: true, /** semicolon(;) 여부 */
  }
  ```

- 함수 선언 컨벤션

  ```js
  // #1 (컴포넌트에 문제가 없다면 이 방법으로)
  export default function a() {
      //...
  }
  
  // #2 (다른 함수 선언 과정에서는 호이스팅 이슈 방지를 위해 화살표 함수로)
  const a = () => {}
  export default a
  
  // 이 부분은 나중에 문제 발견되면 수정할 수 있으니까 일단 1번(컴포넌트), 2번(함수)
  ```

  
<br></br>
## 브랜치 컨벤션

- Git Flow 전략
  - main: 제품으로 출시될 수 있는 브랜치
  - dev : 다음 출시 버전을 개발하는 브랜치
  - feat : 기능을 개발하는 브랜치
  - hotfix : 출시 이후 버그 수정 브랜치
- Branch 규칙
  - `feat/"기능명"`
  - `hotfix/"기능명"`
  - ex) `feat/login`


<br></br>
## 커밋 컨벤션
> 커밋 단위: `기능_feature` 단위로 기준은 잡지만, 개인마다 알아서

- 본인이 리뷰한다고 생각했을 때 적당한 분량으로 작성

  ```bash
  git commit -m "feature: 기능명
  	body
  	footer
  "
  ```

- 리뷰 활발히 진행할 것