### How to correctly use axios params with arrays

[참고링크](https://stackoverflow.com/questions/49944387/how-to-correctly-use-axios-params-with-arrays)  

구현예정인 API 중 Client으로부터 전달받은 Deck 정보를 바탕으로 챔프를 추천하는 API가 있다.
Server에 데이터를 보내긴하지만, `CREATE`, `UPDATE`, `DELETE`가 발생하지 않고 business logic 만 수행되기 때문에 Deck Controller에서 이를 처리하는 것이 바람직하다고 생각했고, Client에서 axios 요청을 보낼 때 method는 `GET`으로 정하게 되었다. 보통 `GET` 요청을 보낼 때 id, email 혹은 username 정도의 문자열 데이터만 params나 query string 을 통해 넘겨주었었는데, 이번에는 Client에서 build 중인 Deck이 갖고 있는 모든 Champion_id를 Server로 보내주어야 한다.

[qs](https://www.npmjs.com/package/qs) 라이브러리를 사용하면 해당 작업을 쉽게 해결할 수 있다.
아래는 예시코드이다.
```js
axios.get('/myController/myAction', {
  params: {
    storeIds: [1,2,3]
  },
  paramsSerializer: params => {
    return qs.stringify(params)
  }
})
```

