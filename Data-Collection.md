# Changes

### Updates
As of August 18th, 2021 at 02:00 UTC, the recording of the following properties was started:

 - `program_id`
 - `timestamp`
 - `rank`
 - `votes`
 - `forks`

As of January 20th, 2022 at 04:00 UTC, the recording of the following properties was started:

 - `comments`
 - `commentVotes`
 - `replies`

### Technical
| <span title="Start of data collection (ISO 8601)">Begin</span>  | <span title="Number of programs fetched form the Hotlist">Snapshot Size (programs)</span> | <span title="How often data was fetched from the Hotlist">Frequency (hours)</span>
|--|--|--|
| `2021-08-18T06:00:02.000Z` | 100 | 1


### Schema

 -  `_id`
 -  `program_id`
Program ID
 -  `timestamp`
 Time of retrieval s a JavaScript UNIX timestamp
 -  `rank`
 Position on the Hotlist
 -  `votes`
Votes at the time of retrieval
 -  `forks`
The number of spin-offs. Khan Academy subtracts spin-offs created by child accounts from the count so negative values are possible.
 -  `comments`
Number of comments under the "Tips & Thanks" section
 -  `commentVotes`
Total number of votes given in the "Tips & Thanks" section
 -  `replies`
Total number of replies to comments in the "Tips & Thanks" section