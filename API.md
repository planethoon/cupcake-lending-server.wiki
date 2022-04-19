
Cupcake Lending 서비스의 API는 두가지 입니다.

## Get Plan By Address
**`GET /plans?lenderAddr=(지갑주소)`**

### Request
**[ Parameters ]**
- lenderAddr: (string) 자신의 플랜을 확인하고자 하는 렌더의 주소

### Response
**[ 200 ]**
- 정상적으로 로그인 한 경우

```
{
  messages: 'success',
  data: {
    plans: [
      {
          planId: 1,
          planModelId: 1
          lender: "0x12o3u",
          erc20ContractAddr: "0xo234u5o",
          initialBalance: 120000,
          availableBalance: 30000
      }, {...}, {...}
    ]
  }
}
```

**[ 400 ]**
- 파라미터가 올바르지 않은 경우

```
{
  "message": "Wrong Parameter"
}
```

**[ 500 ]**
- 서버 내부에서 에러가 일어난 경우

```
{
  "message": "Internal Server Error"
}
```