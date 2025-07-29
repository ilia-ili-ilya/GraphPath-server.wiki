## Level
```json
{
  "name": "A678C678D0A",
  "number_of_vertices": 5,
  "number_of_edges": 8,
  "edges": [
    {
      "start": 3,
      "finish": 0
    }
  ],
  "positions": [
    {
      "x": 0.179,
      "y": 0.57
    }
  ]
}
```

Имя это просто какая-то случайная строка, главное что уникальная. Координаты точек на отрезке [0, 1].

## Player


```json
{
  "name": "Player_123",
  "rating_solo": 284,
  "rating_multiplayer": 1219,
  "gold": 99000,
  "diamonds": 24,
  "boxes": {
    "bronze": 3,
    "silver": 1,
    "gold": 0,
    "diamond": 0
  },
  "cards": [
    {
      "number": 130,
      "level": 3
    }
  ],
  "chosen_cards": {
    "first": 2,
    "second": 0,
    "third": 7
  },
  "personal_level": Level,
  "acceptable_vertex_lists": [
    "first_name_of_list": true,
    "second_name_of_list": false
  ]
}
```

personal_level и acceptable_vertex_lists нужны для дуэлей, возможно удастся придумать лучшую систему для них.
