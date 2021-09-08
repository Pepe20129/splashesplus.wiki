This mod reads splashes from a `splashes.json` file instead of the `splashes.txt` file.

The format is simple:
```
{
    "is_you": true/false (defaults to false),
    "normal_splahes": [
        "Regular splashes",
        "in a string array"
    ],
    "time_splashes": {
    "<time regex>": "splash"
    }
}
```

Here's an example:
```
{
    "is_you": false,
    "normal_splashes": [
        "As seen on TV!",
        "Awesome!",
        "100% pure!",
        "May contain nuts!"
    ],
    "time_splashes": {
        "202.-..-.3 0[0-9]:..:..": "this splash only appears if the year begins with \"202\", the day ends with \"3\" and it's between midnight and 10"
    }
}
```

You can also use these percent codes in any splash:

`%playerName`: The username of the current player.

`%playername`: The username of the current player in lowercase.

`%PLAYERNAME`: The username of the current player in uppercase.

`%Y`: The current year.

`%y`: The last 2 digits of the current year.

`%m`: The current month (numeric).

`%d`: The current day.

`%F`: The current date in the `YYYY-mm-dd` format.