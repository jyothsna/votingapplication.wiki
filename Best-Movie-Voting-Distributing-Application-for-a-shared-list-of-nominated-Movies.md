
## Features Overview
There are 2 categories of APIs supported
APIs for Admin functionality – Used by Voting Application Admins
APIs for Voting functionality – Used by Judges

## Admin API has the following APIs 
(refer API section: https://github.com/jyothsna/votingapplication/wiki/API )
1)	Restart Voting to extend the Voting period
2)	Add movies to nominated movies list
3)	Add judges for voting for Best Movie
4)	Get List of Judges
5)	Clear Movies and Judges
6)	Start Voting period(resets all votes for all movies)

## Voting API has the following APIs
1)	Get List of Nominated Movies
2)	Submit Best Movie Vote
3)	Get Best voted Movie

## Assumptions
1)	No authentication implemented for calling the APIs
2)	No authorization implemented to isolate admin API , Voting API
3)	Once a Judge submits his vote, not allowed to change/delete even if voting period hasn’t ended.
4)	If no votes are submitted or if more than 1 movie has max votes, all movies that have max votes will be awarded Best Movie. Meaning there will be a tie among them.
5)	Movie nomination is disallowed when Voting period has Started
6)      Admin cannot reset(clear movies/judges) the system when voting is in progress.
7)      Best Voted Movie is not revealed until voting has started and then finished.
8)      Voting period is set for 20 seconds by default.
9)      Voting extension is allowed in minutes.

## Test Plan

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

TODO items
1)	Autowire retrieving expected error messages and success messages instead of hardcoding
2)	Extend exception handlers to customize throwing appropriate exceptions.
3)	Feed the test data from a sample golden data that exists in DB instead of directly talking to server’s DB.(in case there is huge data, retrieving may take some time due to poor mechanisms to findall entries instead of select entries).
4)	Adding movies,judges, instead of adding one after another to DB, there could be a better way to add bulk entries.
5)	Use enum for different error types for submitting code and other places
6)	Have consistency in method names
7)	Handle NullPointerExceptions (say for submitting movie with null title and add related test cases).
8)	Add proper logging for debugging tests and server
9)	Add few test cases to add existing judges/movies again and expect error.
10)	Add test case: Verify restart voting with a different duration test case
11)	For startvoting, verify that any previous votes are cleared.

