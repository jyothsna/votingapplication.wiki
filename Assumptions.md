 1)  No authentication implemented for calling the APIs
 2)  No authorization implemented to isolate admin API , Voting API
 3)  Once a Judge submits his vote, not allowed to change/delete even if voting period hasn’t ended.
 4)  If no votes are submitted or if more than 1 movie has max votes, all movies that have max votes will be awarded Best Movie. Meaning there will be a tie among them.
 5)  Movie nomination is disallowed when Voting period has Started
 6)  Admin cannot reset(clear movies/judges) the system when voting is in progress.
 7)  Best Voted Movie is not revealed until voting has started and then finished.
 8)  Voting period is set for 20 seconds by default.
 9)  Voting extension is allowed in minutes.
10) Scalability is not considered.