####데이터 입력

    POST: /api/v0.1/data/
    { item: "item",
      money: 3000
    }
Result

    { code: "OK" }`

####데이터 리스트

    GET: /api/v0.1/data/
Result

    { [{item: "item", money: 3000}]}