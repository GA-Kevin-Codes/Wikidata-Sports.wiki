[Major League Baseball](https://en.wikipedia.org/wiki/Major_League_Baseball) is played from March through November each year by 30 teams (29 United States, 1 Canada). The script used uses the official [nlb.com](https://www.mlb.com) gamed scores to update each game within an hour of completion to Wikidata using the MediaWiki API. Prior to the start of each season, a season scheduler seeding script goes through and populates games data from the released schedule. The schedule is typically released late in the year previous so this script will run when no other script is running due to its heavy creation load and to avoid conflicts.

The season scheduler script uses the following format:

```
Game item
- label (en) = Away Team at Home Team (Month D, YYYY)
- description (en) = Major League Baseball ... on Month D, YYYY.

- P31 = baseball game
  - refs: P854 schedule URL, P813 retrieved date

- P118 = Major League Baseball
  - refs: P854 schedule URL, P813 retrieved date

- P641 = baseball
  - refs: P854 schedule URL, P813 retrieved date

- P361 = season item
  - refs: P854 schedule URL, P813 retrieved date

- P585 = official date
  - refs: P854 schedule URL, P813 retrieved date

- P276 = venue
  - refs: P854 schedule URL, P813 retrieved date

- P856 = MLB gameday URL
  - qualifier: P407 = English
  - refs: P854 schedule URL, P813 retrieved date

- P6269 = MLB live-feed API URL
  - qualifier: P2700 = HTTPS
  - refs: P854 schedule URL, P813 retrieved date

- P1923 = home team
  - qualifier: P3831 = home team
  - refs: P854 schedule URL, P813 retrieved date

- P1923 = away team
  - qualifier: P3831 = away team
  - refs: P854 schedule URL, P813 retrieved date
```