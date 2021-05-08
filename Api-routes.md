# Api routes

All routes begin by `/api/`

## Get
Get routes return a list of questions depending the [Minigame Tag](https://github.com/Culturistes/api/wiki/Minigame-Tags).
### How to use

`/api/{tag}/get?n={n}`

Where {[tag](https://github.com/Culturistes/api/wiki/Minigame-Tags)} is the tag of the Minigame and {n} the number of questions that we want.

### Example
`https//api.culturiste.remiruc.fr/api/quiz/get?n=10`

Return 10 random questions from the quiz minigame.