This page provides a look into each developer's process for the project

# Brandon Bower
### 10/02/2020 Friday meeting:
Group Goals: Get group text working, set up drive, git, and presentation <br/>
Personal Goals: None <br/>
Accomplished?: Yes, all things got set up <br/>

### 10/05/2020 Monday meeting:
Group Goals: work on presentation<br/>
Personal Goals: get gpx working for next meeting.<br/>
Accomplished?: Yes, got gpx reading working. Presentation complete<br/>

### 10/07/2020 Wednesday meeting:
Personal Goals: Get reverse geocoding (api, lat/long to street address) working for next meeting, using Open Route Service<br/>
Accomplished?: Yes got a basic reverse geocoding working, using Open Route Service<br/>

### 10/09/2020 Friday meeting:
Quetions:<br/>
  Flask virtual environment, how does that work for other users<br/>
  How much hand holding on api keys do we need to do?<br/>

Mapuauna noted that she got Flask file upload working<br/>

Personal Goals: Get Turn detection working<br/>
Accomplished?: No, ran into problems with Open Route Service (see below)<br/>

Turn detection notes:<br/>
	Errors that came up and need to be handled:<br/>
		Cross roads are technically multiple streets.<br/>
		How to handle incorrect street guesses, how am I sure a turn is happening.<br/>
	General Notes:<br/>
		Open Route Service doesn't seem very good (can't seem to detect 99/Pacificy Highway/Ivy)<br/>
		Looking into trying Tamu (asked on Piazza what people are using, will go from there)<br/>

### 10/12/2020 Monday meeting:
Switched from Open Route Service to Google, started using googlemaps module<br/>
added gpx.simplify to gpxparse.py<br/>

### 10/14/2020 Wednesday Meeting:
Decided to use directions method over binary search<br/>
	-Note: Must include powered by Google logo<br/>
Got basic directions flow working, just need to work on ironing out output<br/>
Personal Goals: Work on getting a better output<br/>
Accomplished?: Kind of, got a cleaner output but still probably not the final form of it<br/>

### 10/16/2020 Friday
Started work on function to clean up directions received from Google<br/>

### Friday Meeting:
Proposal for project 2:<br/>
	Ideas: We don't have ideas because we are not sure of limitations/parameters<br/>
        Also we are very much focused on project 1<br/>
Max brought up distance: Is it a running total or per-step?<br/>	
	Do we need some sort of check for where the start and end are very similar?<br/>
	Talked about general plan for tests<br/>
	Tests: do we hard code an output to test against, or some other method?<br/>
	Noticed that directions output are wonky(seems to suggest taking streets that aren't on the track)<br/>
		-going to look into finding better tests to see what is going wrong, if anything<br/>
	Talked about documentation, created a git wiki<br/>

### Post Friday Meeting:
Fixed error with too many waypoints being added<br/>
Changed mode to bicycling for directions request<br/>
Found better tests at http://www.gongride.com/cue-sheet and directions seems to be working (except for a trail at the end Google doesn't recognize)<br/>

### 10/18/2020 Sunday:
Removed main functions and call to main from my two files. Removed the prints used for testing as well. Changed some comments<br/>

### 10/19/2020 Monday:
Looked at another test, results were good, looked at some documentation examples. Thinking learning flask may be next on my todo.<br/>
Personal Goals: Learn Flask for next meeting<br/>
Accomplished?: Sort of, I at least have a better understanding of Flask now<br/>

### Monday Meeting:
I presented that I was feeling good about the turn section<br/>
Mapuauna said she is trying to run gpxparse in flask, but is not seeing the prints<br/>
Max brought up documentation, and we realized possibly we should have been pushing to the developer wiki this entire time, instead of one push at the end<br/>
Outside of documentation we need to focus on in/out in Flask, not sure how to run our program from Flask<br/>
What should our output look like? Where does the Powered by Google image go? -on same page as output it would appear<br/>
Project 2?<br/>
	-Not geocoding, Mapuana would like to do something with react(which is in javascript)<br/>
	-Some sort of social media project?<br/>

Still left to do:<br/>
Get input working with launching the program<br/>
properly format/display output<br/>
Install how will that be handled? -Mapuana has a file of needed dependencies that can be used to install<br/>

Clarified only one powered by google image needed<br/>
Mapuana notes to me for looking at the Flask work she had done:<br/>
Kept getting 500 error at first, watch out for that. To run yourself will need to create a virtual environment.<br/>

Max working on tests, going to see if sys will work<br/>
What are we doing with the UTM file? Move to deprecated file so it can still be an available resource?<br/>

Personal Goals: Figure out how a user can run flask, create their own virtual environment, or can we provide that?<br/>
By Wednesday, have some sort of output working<br/>
Accomplished?: Somewhat. Have a better idea of how to get Flask working, based on Tuesday lecture, still don't quite have output working<br/>

### Post Monday meeting:
Had Mapuana push her code, now trying to figure out Flask, was able to get a basic call to execute working, but it does not allow for the multiple file support Mapuana had mentioned before. Figured out redirecting, general idea of how different Flask pages are called.<br/>
# Max Aguirre

# Mapuana Maka