|메소드|경로|설명|
|------|---|---|
|GET|/search?keyword={keyword}|검색 하기|


## 응답바디
### 검색 성공
```
{
    "success": true,
    "message": "검색 성공",
    "data": [
        {
            "recipeIdx": 7,
            "recipeTitle": "맛있는브런치",
            "recipeDesc": "정말 맛있는 계란",
            "recipeTime": "20",
            "recipeDoc": "너무 맛있는 소시지",
            "likes": 0,
            "scraps": 0,
            "createAt": "2020-06-07 05:47:07",
            "recipeThumbnail": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1591476427110.jpg",
            "recipeHashtags": "#하울정식#인가#"
        },
        {
            "recipeIdx": 8,
            "recipeTitle": "맛있는브런치",
            "recipeDesc": "정말 맛있는 계란",
            "recipeTime": "20",
            "recipeDoc": "너무 맛있는 소시지",
            "likes": 0,
            "scraps": 0,
            "createAt": "2020-06-06 21:47:54",
            "recipeThumbnail": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1591480074655.jpg",
            "recipeHashtags": "#하울정식#인가#"
        }
    ]
}

```