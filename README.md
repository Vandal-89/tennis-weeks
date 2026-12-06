# Tennis Weeks

A calendar of the 2027 ATP and WTA tours in Central Time, limited to the four Grand Slams, the ATP Masters 1000s and WTA 1000s, and the ATP 500s and WTA 500s.

- **Day view:** which events are on that day, the usual round, the US channel, and when the day session's first ball is in Central Time.
- **Month view:** a dot for each Slam, 1000 or 500 day, with finals days underlined.
- **Season view:** every event in date order.
- **Filters and search:** ATP, WTA and level filters, and search by tournament or city.

Open the site, tap Share in Safari, then Add to Home Screen.

## Data

Events are in the `T` array in `index.html`. Each row is `[id, tour, tier, name, city, country, surface, start, end, IANA time zone, US channel]`. The tour is `ATP`, `WTA` or `GS` (Grand Slam, both tours).

Champions go in `results.json` as `{"updated": "<ISO time>", "w": {"<id>": [["Men"|"Women"|"", winner, runner-up, score]]}}`.
