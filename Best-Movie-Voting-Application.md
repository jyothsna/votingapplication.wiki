
## Usage:

### 1. Get a list of Nominated Movies

`curl -i -H "Content-Type: application/json" -H "Accept: application/json" http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/movies`

### 2. Get a list of judges

`curl -i -H "Content-Type: application/json" -H "Accept: application/json"  http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/judges`

### 3. Get a list of best voted movie winner

`curl -i -H "Content-Type: application/json" -H "Accept: application/json"  http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/awardGoesTo`

### 4. Admin to start voting

`curl -i -XPOST -H "Content-Type: application/json" -H "Accept: application/json"  http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/startVoting`

### 5. Admin to add movie to list of nominated movies

`curl -i -XPOST -H "Content-Type: application/json" -H "Accept: application/json" -d"{\"title\":\"newMovie1021\", \"genre\":\"newgenre1021\"}" http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/movie`

### 6. Admin to add judges

`curl -i -XPOST -H "Content-Type: application/json" -H "Accept: application/json" -d"{\"name\":\"newJudge1025\"}" http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/judge`

### 7. Admin to delete all the judges and movies from the system

`curl -i -XPOST -H "Content-Type: application/json" -H "Accept: application/json"  http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/resetVoting`

### 8. Admin to extend voting period by 1 minute

`curl -i -XPOST -H "Content-Type: application/json" -H "Accept: application/json"  http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/restartVoting/

### 9. Judge to submit vote for an nominated movie

`curl -i -XPOST -H "Content-Type: application/json" -H "Accept: application/json" -d"{\"movieTitle\":\"movie1\", \"judge\":\"judge1\"}"  http://ec2-34-210-156-162.us-west-2.compute.amazonaws.com:8080/vote`
