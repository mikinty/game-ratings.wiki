# API Endpoints

We have a few endpoints to help 

- Allow clients to submit results of games or matches, which will be to calculate
rating (example)
  - Probably a POST request and just submit a `GameResult` object, e.g. `result(res: GameResult)`
- Allow clients to fetch rating data for a given player (example)
  - GET request `player(id: string)`
- Allow clients to fetch the top 10 players by rating
  - GET request maybe `top(n: int)`

### `GameResult` object

It makes sense to store this object by `id`

```json
{
  "id":"gr-1",
  "date":"string",
  "participants ": [ "player-1", "player-2"],
  "outcome":{
      "winner":"player-1",
      "loser":"player-2"
  }
}
```

### `PlayerRating` object

It makes sense to store this object by `player_id`

```json
{
  "player_id":"player-1",
  "rating":"7250",
  "wins":27,
  "losses":15,
  "draws":2
}
```

