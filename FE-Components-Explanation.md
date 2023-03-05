# FE Components Explanation

## [atoms]

- **Modal**

  - 적용할 내용
    - 닫기 버튼
    - 회색 반투명 배경
    - children

  - props
    - isOpen
    - width(optional)
    - height(optional) 


- **Logo**
  - props
    - size

- **MyText**

- **MyInput**

  - 적용할 내용
    - clear button(optional)

  - props
    - value, inputHandler
    - isClearShown(optional) 


- **MyTextArea**

  - 적용할 내용
    - 2줄까지 보여주고 그 이상으로 넘어가면 스크롤

  - props
    - value, inputHandler


- **MyIcon**

- **MyText**

- **SquareBtn**

  - 사용하는 atoms
    - MyText
    - MyIcon

  - 적용할 내용
    - border-radius
    - isSelected
    - padding
    - margin

  - props
    - width(optional)
    - height(optional)
    - font-size(sm, md, lg => 기준 세워서 설정)
    - theme


- **CardBtn**

  - 사용하는 atoms
    - MyText
    - MyIcon

  - 적용할 내용
    - padding
    - margin

  - props
    - width(optional)
    - height(optional)
    - font-size


- **LongBtn**

  - 프레임 만들어서 MyDiv처럼 사용

    - children 받아서 내부 렌더링

      ```js
      <span>{children}</span>
      ```


  - props

    - isSelected




## [molecules]

### comment/

- **CommentTable**

- **Comment**

- **CommentInput**



### navbar/

- **NavBar**
  - NavBar 완성본


- **ActiveNavBar**
- **NonActiveNavBar** 
- **NavBarItem**



### pagination/

- **pagination**



### modal/

- **reportModal**
- **loginModal**
- **confirmModal**
- **emojiModal**

 

## [organisms]

### common/

- **ReasonForReportBtn**

- **MyPageItemBtn**

- **GameCreateCard** 



### myPageContent/

- **MyInfoItemBtn**

- **MyInfoCotentTable**



## [pages]

**MainPage.tsx**

### Game/

- **GamePage.tsx**
  - `path: /:gameId/?now-page=hot`


- **GameCreateOrUpdatePage.tsx**

  - `path: /game/create`

  - `path: /:gameId/update`




### Category/ 

- **CategoryContentPage.tsx**
  - `path: /category/:categoryName`


- **CategoryListPage.tsx**
  - `path: /category`



**MyInfoPage.tsx**

**NotFound404Page.tsx**