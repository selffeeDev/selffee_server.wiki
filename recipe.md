|메소드|경로|설명|
|------|---|---|
|POST|/recipe|레시피 쓰기|


## 요청바디
```
{
    "recipeTitle": "맛있는 브런치"
    "recipeTime" : 20,
    "recipeHashtags" : "#하울정식#인가#",
    "recipeDesc": "정말 맛있는 계란",
    "recipeDoc": "너무 맛있는 소시지",   
  }


```


##응답성공
### 레시피 추가 성공
```
{
    "status": 200,
    "success": true,
    "message": "회원가입 성공"
}
```

## 응답실패
### 입력되지 않은 값이 있다.

```
 {

   success: false,
   message: message

  }

```