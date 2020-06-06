| URI                                   | METHOD | Description             |
| ------------------------------------- | ------ | ----------------------- |
| /main                                 | GET    | 메인화면 불러오기       |
| /search?keyword={keyword}             | GET    | 검색 하기               |
| /recipe/like?recipeIdx={recipeIdx}                          | UPDATE   | 좋아요 하기             |
| /recipe/scrap?recipeIdx={recipeIdx}                         | UPDATE   | 찜하기                  |
| /recipe?recipeIdx={recipeIdx}         | GET    | 레시피 불러오기         |
| /users/myPage?category={category}     | GET    | 마이페이지 불러오기     |
| /recipe                               | POST   | 레시피 쓰기             |
| /users/myRecipe?recipeIdx={recipeIdx} | GET    | 내가 쓴 레시피 불러오기 |
| /recipe/cancelLike?recipeIdx={recipeIdx}                    | UPDATE   | 좋아요 취소하기         |
| /recipe/cancelScrap?recipeIdx={recipeIdx}                   | UPDATE   | 찜 취소하기         |


> * ['/main' - 메인화면 불러오기](main)
> * ['/search?keyword={keyword}' - 검색 하기](search)
> * ['/recipe/like?recipeIdx={recipeIdx}'-좋아요 하기](like)
> * ['/recipe/scrap?recipeIdx={recipeIdx}' - 찜 하기](scrap)
> * ['/recipe?recipeIdx={recipeIdx}' - 레시피 불러오기](getRecipe)
> * ['/users/myPage?category={category}'-마이페이지 불러오기](getmyPage)
> * ['/recipe'-레시피 쓰기](recipe)
> * ['/users/myRecipe?recipeIdx={recipeIdx}'-내가 쓴 레시피 불러오기](getrecipe)
> * ['/recipe/cancelLike?recipeIdx={recipeIdx}'-좋아요 취소하기](cancellike)
> * ['/recipe/cancelScrap?recipeIdx={recipeIdx}'-찜 취소하기](cancelscrap)

