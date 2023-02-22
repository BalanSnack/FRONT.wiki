# FE Components Explanation

[toc]

## atoms

### common

#### Modal



#### Logo

- props
  - size

 

#### Input



#### MyIcon



#### MyText



#### SquareBtn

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

#### CardBtn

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

#### LongBtn

- 프레임 만들어서 MyDiv처럼 사용

  - children 받아서 내부 렌더링

    ```js
    <LongBtn>{children}</LognBtn>
    ```

- props

  - isSelected



## molecules

### common/

#### Input

#### Comment  



### navbar/

#### NavBar

#### ActiveNavBar

#### NonActiveNavBar 

#### NavBarItem



### pagination



### modal/

#### reportModal

#### loginModal

#### confirmModal

#### emojiModal



## organisms

### common/

#### ReasonForReportBtn

#### MyPageItemBtn

#### GameCreateCard



## pages

 ### Main

### Login

### Game

### CreateGame

### MyPage

### NotFound404