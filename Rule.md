### **`Communication`**
- 하루 한 번 이상 미팅 진행하기 :smile: 
- 진행상황 공유하기 :handshake:
- 팀원이 잘한 점 칭찬해주기 :clap: 
- Discussion Driven Development :family_man_girl_boy: 

### **`Commit Message Convention`**
- [커밋 컨벤션 참고링크](https://overcome-the-limits.tistory.com/entry/%ED%98%91%EC%97%85-%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-git-%EC%BB%A4%EB%B0%8B%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)  <br/>  
![image](https://user-images.githubusercontent.com/38288479/130414412-1af4056f-178e-4fa2-821e-1fe6fc3dd0ca.png)

### **`PR Convention`**
- 제목
  - Client / feat:login, logout, {그 외 작업한 기능}
- 본문
```
## PR_TEMPLATE.md
## 개요
내용을 적어주세요.

## 작업사항
내용을 적어주세요.

## 변경로직
내용을 적어주세요.

## 스크린샷(optional)
```

### `Merge Rule`

- 팀원간 `합의` 후에 merge를 진행한다.
- 구현이 완료되었고, 팀원의 리뷰가 끝난 코드를 merge 한다.
- 구현이 완료되지 않았더라도 작성한 부분에 대하여 코드 리뷰를 진행한다.

### **`Branch Name Convention`**

- [Branch 형식 참고링크](https://velog.io/@kim-jaemin420/Git-branch-naming)  <br/>
- feat/{기능요약}
  - ex) feat/login

### `Code Formatter`
- client
  - [Prettier](https://developer0809.tistory.com/86)
- server
  - [Prettier & ESLint](https://velog.io/@josworks27/ESLint-Prettier-%EC%84%A4%EC%A0%95-%EB%B0%B1%EC%97%94%EB%93%9C)

### `Annotation`

 **한 줄 주석**

- 하단의 코드를 설명하기 위해 독립된 줄에 주석 작성
- 주석 앞의 코드를 설명하기 위해 줄 끝에 주석 작성
- 여러 줄에 걸친 설명일 때는 사용하지 않기.
- 독립된 줄에 한 줄 주석 작성 시에는 설명할 코드와 같은 단계 들여쓰기 사용하며, 이전 줄은 한 줄 비우기.

```jsx
// 좋은 예
if (age > 20) {

    // 이 줄은 나이가 20살 이상일 때만 실행됩니다.
    showAdultMovie();
}

// 나쁜 예: 이전 줄에 공백이 없어 가독성이 떨어짐
if (age > 20) {
    // 이 줄은 나이가 20살 이상일 때만 실행됩니다.
    showAdultMovie();
}
```

 **여러 줄 주석**

- 첫 번째 줄은 여러 줄 주석을 여는 방법인 /*를 삽입하며, 다른 텍스트는 넣지 않기.
- 그 다음 줄 부터는 *와 텍스트를 입력하는데 첫 째 줄의 *과 열을 맞춘다. *과 텍스트 사이에는 공백 하나를 넣어주기.
- 마지막 줄은 여러 줄 주석을 닫는 방법인 */를 삽입하며 다른 텍스트는 넣지 않기.

```jsx
// 좋은 예
if (age > 20) {

    /*
     * 이 코드는 만으로 나이가 20세 이상인 것이 아니고
     * 그냥 20세 이상 아니아니 이게 아니고
     * 아 아닙니다 만으로 나이가 20세 이상인
     * 사람을 판별하기 위한 조건문입니다.
     */
    showAdultMovie();
}

// 나쁜 예: 이전 줄에 공백이 없어 가독성이 떨어짐
if (age > 20) {
    /*
     * 이 코드는 만으로 나이가 20세 이상인 것이 아니고
     * 그냥 20세 이상 아니아니 이게 아니고
     * 아 아닙니다 만으로 나이가 20세 이상인
     * 사람을 판별하기 위한 조건문입니다.
     */
    showAdultMovie();
}
```

**주석 어노테이션**

어노테이션은 코드에 추가적인 설명을 더한다. 한 단어이며 그 뒤에 콜론이 붙이기.

- TODO : 코드를 다 작성하지 않음. 다음에 작성할 내용이 반드시 기술되어 있어야 한다.
- FIXME : 코드에 문제가 있어 수정해야한다.
- REVIEW : 변경 가능성이 있거나 더 나은 방법이 있을 수 있음으로 리뷰가 필요한 코드를 의미.

## Code Formatter 적용시 To Be Deleted
### `리터럴`

문자열: "안녕하세요" 큰 따옴표로 입력한다.

숫자:  정수,부동 소수점, 지수표현법을 이용한 정수를 사용한다

배열: ["안녕하세요", "안녕하세요"]

객체:  프로퍼티와 메소드를 구분하기 위해 띄어 쓴다.

### `세미콜론`

줄이 끝나는 지점에는 세미콜론을 찍어준다.

### **`Variable Name Convention`**

- 변수 이름은 camel- case를 쓴다 ex)clientLogin
- 변수는 구체적인 의미를 가지고 있어야 한다.

### `Function Name Convention`

- 함수 이름도 변수와 같이 camel-case를 쓴다.
- function을 써서 함수를 만들때는 함수 앞에 괄호를 바로 붙여 쓴다.
- 화살표 함수를 써서 만들때는 괄호를 띄어 쓴다.

```jsx
function getName() {
  return "codestates";
}

const getName = () => "codestates"
```

- 앞에 행동과 뒤에 변하는 값을 넣는다. ex)getPropety, readGameStatus

# TODO
### **`Folder & File Name Convention`**

- Client
  - To Be Discussed
- Server
  - To Be Discussed

### **`Node & npm version`**

- Node v14.17.5
- npm v6.14.14
