# Api routes

All routes begin by `/api/`

## Get
### How to use
Get routes return a list of questions depending the [Minigame Tag](https://github.com/Culturistes/api/wiki/Minigame-Tags).

`/api/{[tag](https://github.com/Culturistes/api/wiki/Minigame-Tags)}/get?n={n}`

Where {tag} is the tag of the Minigame and {n} the number of questions that we want.

### Example
`https//api.culturiste.remiruc.fr/api/quiz/get?n=10`

Return 10 random questions from the quiz minigame.