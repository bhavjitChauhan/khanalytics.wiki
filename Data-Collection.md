### Technical

| <span title="Start of data collection (ISO 8601)">Begin</span>  | <span title="Number of programs fetched form the Hotlist">Snapshot Size (programs)</span> | <span title="How often data was fetched from the Hotlist">Frequency (hours)</span> | Size per Entry (bytes)
|--|--|--|--|
| `2021-08-18T06:00:02.000Z` | 100 | 1 | 163


### Schema

The following properties are collected as is from Khan Academy's internal API at the time of retrieval.

| Property | Description |
| --- | --- |
| `id` | Khan Academy program ID |
| `timestamp` | Milliseconds since Unix epoch |
| `rank` | Position on the [Hotlist](https://www.khanacademy.org/computing/computer-programming/browse) |
| `votes` | Program votes |
| `forks` | Progam spin-offs |
| `comments` | Number of comments under the program's "Tips & Thanks" section |
| `upvotes` | Sum of votes for all comments under the program's "Tips & Thanks" section |
| `replies` | Sum of replies to all comments under the program's "Tips & Thanks" section |
