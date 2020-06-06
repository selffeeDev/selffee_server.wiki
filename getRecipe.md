|메소드|경로|설명|
|------|---|---|
|GET|/recipe?recipeIdx={recipeIdx}|레시피 불러오기|


## 응답바디
### 레시피 검색 성공
```
{
    "success": true,
    "message": "검색 성공",
    "data": [
        {
            "recipeIdx": 4,
            "recipeTitle": "둘이 먹다가 셋이 죽는 샌드위치",
            "recipeDesc": "겁나게 맛있는 샌드위치",
            "recipeTime": "20",
            "recipeDoc": "그 찐따같던 샌드위치가 맞냐..?",
            "likes": 13,
            "scraps": -2,
            "createAt": "2020-06-07 05:06:22",
            "recipeThumbnail": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1591473981885.jpg",
            "recipeHashtags": "#샌드위치#존맛탱#창조살인"
        }
    ]
}

```