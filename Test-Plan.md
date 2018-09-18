Updated Test Plan available at [Integration Testing Plan](https://github.com/jyothsna/votingapplication/blob/master/Integration%20Test%20Plan%20Voting%20APP.doc)
## Test Cases

Positive Test Cases
1)	Judges should be able to retrieve List of Nominated Movies
2)	Admin should be able to get List of Judges
3)	Judges should be able to submit votes ()
4)	Judges should be able to find the Best Voted Movie after Voting period ends
5)	Admin should be able to extend the voting period
6)	Admin should be able to clear the movies and Judges
7)	Admin should be able to add judges for voting for Best Movie
8)	Admin should be able to add Movies to Nominated Movies List (before voting starts.(TODO))

Negative Test Cases
1)	Unsupported  Method calls should be handled gracefully
2)	Same Judge cannot vote more than 1 time
3)	Same Judge cannot vote more than 1 time even if voting period is extended
4)	A Judge who has not voted before should be able to vote if Voting period is extended
5)	A Judge who is elected after the voting period is extended should be able to vote
6)	An admin cannot add new movies to nominated list of movies when Voting period has started.
7)	A non-existing movie cannot be voted , proper error should be returned
8)	A non-existing judge cannot vote, proper error should be returned
9)	Best movie cannot be listed if Voting period is extended
10)	An Admin cannot add new movies to nominated list of movies when Voting period is extended.


