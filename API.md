
Cupcake Lending 서비스의 API는 두가지 입니다.

## Get Plans By Lender's Address
> 특정 사용자의 플랜 목록을 가져옵니다.

**`GET /plans?lenderAddr=(지갑주소)`**

### Request
**[ Parameters ]**
- lenderAddr: 자신의 플랜을 확인하고자 하는 렌더의 주소

### Response
**[ Status 200 ]**
> 정상적으로 로그인 한 경우

```
{
  message: 'success',
  data: {
    plans: [
      {
          planId: 1,
          planModelId: 1
          lender: "0x12o3u",
          erc20ContractAddr: "0xo234u5o",
          initialBalance: 120000,
          availableBalance: 30000,
          isStopped: false
      }, {...}, {...}
    ]
  }
}
```


**[ Status 400 ]**
> 파라미터가 올바르지 않은 경우

```
{
  "message": "Wrong Parameter"
}
```

**[ Status 500 ]**
> 서버 내부에서 에러가 일어난 경우

```
{
  "message": "Internal Server Error"
}
```

## Get Proper Plan
> `beginLoan` 시, loan의 조건에 맞는 plan의 id를 제공합니다.

**`GET /planModelId={id}&loanPrice={price}`**


### Request
**[ parameters ]**
- planModelId: borrower가 선택한 플랜 모델의 아이디
- loanPrice: 담보물의 가격

### Response
**[ Status 200 ]**
> 대출이 정상적으로 실행된 경우

```
{
  message: 'success',
  data: {
    planId: 10
  }
}
```

**[ Status 400 ]**
> 파라미터가 올바르지 않은 경우

```
{
  "message": "Wrong Parameter"
}
```

**[ Status 500 ]**
> 서버 내부에서 에러가 일어난 경우

```
{
  "message": "Internal Server Error"
}
```

## Stop Plan
**`PUT /plans/:planId/stop`**
> plan을 멈춥니다.

### Request
**[ parameters ]**
- planId: 멈출 플랜의 ID

### Response
**[ Status 200 ]**
> 

```
{
  message: 'success',
}
```

**[ Status 400 ]**
> 파라미터가 올바르지 않은 경우

```
{
  "message": "Wrong Parameter"
}
```

**[ Status 500 ]**
> 서버 내부에서 에러가 일어난 경우

```
{
  "message": "Internal Server Error"
}
```


## Resume Plan
**`PUT /plans/:planId/resume`**
> plan을 재개합니다.

### Request
**[ parameters ]**
- planId: 재개할 플랜의 ID

### Response
**[ Status 200 ]**
> 

```
{
  message: 'success',
}
```

**[ Status 400 ]**
> 파라미터가 올바르지 않은 경우

```
{
  "message": "Wrong Parameter"
}
```

**[ Status 500 ]**
> 서버 내부에서 에러가 일어난 경우

```
{
  "message": "Internal Server Error"
}
```
