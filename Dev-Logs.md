This page provides a look into each developer's process for the project

# Brandon Bower
### 10/02/2020 Friday meeting:
Group Goals: Get group text working, set up drive, git, and presentation 
Personal Goals: None
Accomplished?: Yes, all things got set up 

### 10/05/2020 Monday meeting:
Group Goals: work on presentation
Personal Goals: get gpx working for next meeting.
Accomplished?: Yes, got gpx reading working. Presentation complete

### 10/07/2020 Wednesday meeting:
Personal Goals: Get reverse geocoding (api, lat/long to street address) working for next meeting, using Open Route Service
Accomplished?: Yes got a basic reverse geocoding working, using Open Route Service

### 10/09/2020 Friday meeting:
Quetions:
  Flask virtual environment, how does that work for other users
  How much hand holding on api keys do we need to do?

Mapuauna noted that she got Flask file upload working

Personal Goals: Get Turn detection working
Accomplished?: No, ran into problems with Open Route Service (see below)

Turn detection notes:
	Errors that came up and need to be handled:
		Cross roads are technically multiple streets.
		How to handle incorrect street guesses, how am I sure a turn is happening.
	General Notes:
		Open Route Service doesn't seem very good (can't seem to detect 99/Pacificy Highway/Ivy)
		Looking into trying Tamu (asked on Piazza what people are using, will go from there)

### 10/12/2020:
Switched from Open Route Service to Google, started using googlemaps module
added gpx.simplify to gpxparse.py

### 10/14/2020 Wednesday Meeting:
Decided to use directions method over binary search
	-Note: Must include powered by Google logo
Got basic directions flow working, just need to work on ironing out output
Personal Goals: Work on getting a better output
Accomplished?: Kind of, got a cleaner output but still probably not the final form of it

### 10/16/2020 Friday
Started work on function to clean up directions received from Google

### Friday Meeting:
Proposal for project 2:
	Ideas: We don't have ideas because we are not sure of limitations/parameters
        Also we are very much focused on project 1
Maxine brought up distance:
	Is it a running total or per-step?	
	Do we need some sort of check for where the start and end are very similar? 
	Talked about general plan for tests
	Tests: do we hard code an output to test against, or some other method?
	Noticed that directions output are wonky(seems to suggest taking streets that aren't on the track)
		-going to look into finding better tests to see what is going wrong, if anything 
	Talked about documentation, created a git wiki

### Post Friday Meeting:
Fixed error with too many waypoints being added
Changed mode to bicycling for directions request
Found better tests at http://www.gongride.com/cue-sheet and directions seems to be working (except for a trail at the end Google doesn't recognize)

### 10/18/2020 Sunday
Removed main functions and call to main from my two files. Removed the prints used for testing as well. Changed some comments

### 10/19/2020 Monday
Looked at another test, results were good, looked at some documentation examples. Thinking learning flask may be next on my todo.
Personal Goals: Learn Flask for next meeting
Accomplished?: Sort of, I at least have a better understanding of Flask now

### Monday Meeting:
I presented that I was feeling good about the turn section
Mapuauna said she is trying to run gpxparse in flask, but is not seeing the prints
Maxine brought up documentation, and we realized possibly we should have been pushing to the developer wiki this entire time, instead of one push at the end
Outside of documentation we need to focus on in/out in Flask, not sure how to run our program from Flask
What should our output look like? Where does the Powered by Google image go? -on same page as output it would appear
Project 2?
	-Not geocoding, Mapuana would like to do something with react(which is in javascript)
	-Some sort of social media project?

Still left to do:
Get input working with launching the program
properly format/display output
Install how will that be handled? -Mapuana has a file of needed dependencies that can be used to install

Clarified only one powered by google image needed
Mapuana notes to me for looking at the Flask work she had done:
Kept getting 500 error at first, watch out for that. To run yourself will need to create a virtual environment.

Maxine working on tests, going to see if sys will work
What are we doing with the UTM file? Move to deprecated file so it can still be a available resource?

Personal Goals: Figure out how a user can run flask, create their own virtual environment, or can we provide that?
By Wednesday, have some sort of output working
Accomplished?: Somewhat. Have a better idea of how to get Flask working, based on Tuesday lecture, still don't quite have output working

### Post Monday meeting:
Had Mapuana push her code, now trying to figure out Flask, was able to get a basic call to execute working, but it does not allow for the multiple file support Mapuana had mentioned before. Figured out redirecting, general idea of how different Flask pages are called.

# Max Aguirre

# Mapuana Maka