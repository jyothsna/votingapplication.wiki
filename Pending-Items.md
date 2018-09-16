### TODO items
1)	Autowire retrieving expected error messages and success messages instead of hardcoding
2)	Extend exception handlers to customize throwing appropriate exceptions.
3)	Feed the test data from a sample golden data that exists in DB instead of directly talking to server’s DB.(in case there is huge data, retrieving may take some time due to poor mechanisms to findall entries instead of select entries).
4)	Adding movies,judges, instead of adding one after another to DB, there could be a better way to add bulk entries.
5)	Use enum for different error types for submitting vote and other places
6)	Have consistency in method names
7)	Handle NullPointerExceptions (say for submitting movie with null title and add related test cases).
8)	Add proper logging for debugging tests and server
9)	Add few test cases to add existing judges/movies again and expect error.
10)	Add test case: Verify restart voting with a different duration test case
11)	For startvoting, verify that any previous votes are cleared.