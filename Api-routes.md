All routes begin by `/api/`

## Get
Get routes return a list of questions depending the [Minigame Tag](https://github.com/Culturistes/api/wiki/Minigame-Tags).
### How to use

```http
  GET /api/{tag}/get?n={n}
```

| Parameter  | Type     | Description                        |
| :--------- | :------- | :--------------------------------- |
| `tag`      | `string` | **Required**. [Tag](https://github.com/Culturistes/api/wiki/Minigame-Tags) of the minigame |
| `n`      | `int` | **Required**. Number of questions that we want |

### Example
```http
  GET https//api.culturiste.remiruc.fr/api/quiz/get?n=10
```

Return 10 random questions from the quiz minigame.