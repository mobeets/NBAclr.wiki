## Training

The training process is a essentially a "like/dislike" button that the user presses while watching a show and being given the stats.

The full system is in fact made of independently trained "stats demons" that each focus on a particular aspect of the stats. a meta demon decides which of the demons gets focus.

## Types

A _simple comment_ consists of: a stat, a subject, and a timescale.
A _compound comment_ consists of: a pair of simple comments, and a comparator.
All comments also have either a _baseline_ (a set of comments) or a _threshold_ which is used to assess the comment's relevance. (More on this below.)

The timescale of a comment should contain the most recent play.

__Stat__

* lead change
* points
* points per game
* rebounds
* assists
* ...

__Subject/context__

* team
* player
* game
* matchup (i.e., team vs. team)
* (e.g.) when Lebron James is on the bench, or, when Lebron James is shooting worse than 30% in a game.

__Timescale__

* current play
* current quarter
* current game
* current season
* last _ minutes
* last _ games
* since _
* all time


__Relevance__

Given the most recent play, a relevant comment should be generated. The _relevance_ of a comment refers to how rare the event is; for example, if it's never happened before, or is in the top 5th percentile of some distribution, etc.

__Examples__

_Current play_: "Dirk Nowitzki makes a corner 3, putting the Mavericks up 76-75 over the Bucks with 2 minutes left in the 3rd quarter."

_Simple comment_: "This is the 5th lead change this quarter." [Stat: # of lead changes. Subject: Matchup. Timescale: current play. Baseline: Same stat, same subject, for all plays in current quarter. Relevance: 5 lead changes in a quarter is rare.]

_Compound comment_: "The Mavericks are shooting 8 for 10 on threes this game. The Bucks are only 1 for 3."

__Finding relevant comments__

At each point in time we assume relevant comments in the past have already been made. For that reason, after each play we need only to update/check a few stats. For example, if the most recent play was a made two-point attempt, there is no need to check for relevant comments regarding rebounds, or steals, but we do need to check for stats involving 2s, assists, point differential, lead changes, etc.

If each stat gets its own stream, then these streams should act independently, and we only activate the streams that get updated by the most recent play. This will allow us to add in new streams as new types of data become available.

For example, let's assume our first data set is a simple list of updated scores (not even timestamps!):

    Mavericks 0, Rockets 0
    Mavericks 0, Rockets 2
    Mavericks 3, Rockets 2
    Mavericks 3, Rockets 5
    ...

Then the only required streams would be lead changes and point differential. This might be a good starting point...

Now, given the most recent row, the two streams will "compete" to generate the most relevant stat. They do this by searching through subjects (which in this case are always matchups, since the point differential and # of lead changes stats always involve two teams) and timescales to find the most significant stat.

Note that assessing "significance" could require comparing to an historical dataset. This means that the baseline's timescale refers to data from prior games. If your dataset is only the current game, then you can only check timescales that contain moments from the observed (prior) data points.

__Limited example__

So for a prototype, let us assume our only dataset is an ordered list of 4-tuples: (Quarter, HomeTeam, HomeTeamScore, AwayTeam, AwayTeamScore).

Then our only stat streams are: point differential, lead changes.
Which means our only subject is: matchup.
And our only timescales are: current play, current quarter, 1st quarter, 2nd quarter, 3rd quarter, 4th quarter

Also, note that in the first quarter we can only compare the current play to a fixed threshold, or to other similar comments in the same quarter; in the 2nd quarter we could then compare first quarter and second quarter, and so on.

__Assessing relevance__

The baseline defines a set of comments of the same kind as the main comment. The comment's relevance then has to do with its position within the population defined by the baseline (e.g., which percentile of the baseline is the current comment).

A threshold defines a simple value-crossing to test on the current comment (e.g., is the stat above some fixed value).

For a compound comment, the comparator defines how we transform the comment--e.g., into a single dimension. (The identity comparator would keep it in 2d, for example.) So if the comment is about the Mavericks' and Bucks' 3-pt percentage, it might be that we want the difference of these numbers to be above a certain threshold. The comparator is then the _difference_, and the baseline is the set of all other differences.

