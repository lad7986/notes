断言：

可以判断操作是否通过(`PASS` / `FAILED`)

假设定义接口的时候，成功（通过）的状态码是200.

```javascript
pm.test("判断修改灵感是否成功"，function (){
var jsonData = pm.response.json();
pm.expect(jsonData.status).to.eql(200);
});
//看返回的json解析出来的状态码是不是等于200
```

![QQ_1743740260371](./postman之断言.assets/QQ_1743740260371.png)

自动化测试以及连续断言

先给每个操作都设置好断言。

![QQ_1743740474302](./postman之断言.assets/QQ_1743740474302.png)

之后点击`run colliction`

下面的操作可以调整顺序。

![QQ_1743740523891](./postman之断言.assets/QQ_1743740523891.png)

![QQ_1743740548903](./postman之断言.assets/QQ_1743740548903.png)