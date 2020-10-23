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

### 10/21/2020 Wednesday Meeting:<br/>
API KEY:<br/>
I mentioned giving instructions on where the api key should go within execute.py, Max suggested using Flask to do it, which is a good idea.<br/>
	-need to add a text field to insert the key, then have a way to pass it to the upload function<br/>
Alternatively, Max suggested we could also have a text file, that users put their api key into, and have execute.py read it from there.<br/>
	-Whatever we choose to do, should also work with the testing files<br/>
Side note: Got the return added to the execute.py file<br/>
FLASK:<br/>
What output would Flask like best?<br/>
How does Flask output information?<br/>

Things still needing to be finished:<br/>
Output, Reading in the API key, Documentation, Deployment<br/>

Have done by tomorrow:<br/>
Personal Goals: Get output formatted by tomorrow's meeting, have a textfile system for reading the api key in<br/>
Accomplished?: Got output formatted, but we ended up changing the output to better work with Flask. Max got the api key system started<br/>

### 10/22/2020 Thursday Meeting:<br/>
Talked about why Google image might not be showing up. Could be that it was the white version of the image<br/>
	Changing to color version seemed to fix the problem<br/>
Max: Testing having issues finding upload file(since when it calls find turns it does in a different directory). For now just going to add an uploads folder to testing folder<br/>
Where do we want execute? In app.py or on its own?<br/>
Current api key system doesn't seem like it will work<br/>
How should we get at the api key? Can we pass a path? Or maybe a config template to put the key in?<br/>
Output to textfile not working, going to output to string instead<br/>
String output working but newlines aren't showing up<br/>
	-Added a cs style that made newlines work<br/>

### 10/23/2020 Friday:
Final sprint to get everything working<br/>
Fleshed out documentation, made clear installation and user instructions, updated programmer documentation, tested on different machines<br/>
everything is working we're going to make it!<br/>

# Max Aguirre

### Week 1

We had one meeting on Friday, in which we planned how to structure the program, what approach to follow, and made a schedule that detailed our weekly progress plans: We'd get some input processing working (Converting a GPX file into usable data), a basic user interface for users to be able to provide their own GPX files, and the necessary functions to convert the extracted lattitude/longitude coordinates into the UTM system, to facilitate future operations.

### Week 2

Started working on the files: Brandon began writing a file to extract and process GPX files into usable coordinates, while I began writing the file to convert those coordinates into the UTM system, as well as calculating distances between points. Mapuana started working on user input.

On my end, most of this week was spent learning about the UTM coordinate system and trying to think how I would be able to use this system to calculate distances between points. At some point I tried to use the UTM points to calculate distances, but when compared to the distances provided by the geopy.distance module, there was some difference between the two results.

Near the end of the week, Mapuana shifted gears and instead of pursuing a command line input for our minimum product, we decided to set up a Flask application for the program to run on. Meanwhile, on Friday, before our weekly meeting, I met with our professor to try to understand how to use the UTM coordinate system for our purposes.

This week's Friday meeting was mostly a progress report, in which Mapuana said she'd met with our professor too, and together they reworked the program structure and she got a mini Flask tutorial from him.

### Week 3

At the Monday meeting, Brandon reported that the geocoding service we were using was not working properly when it reached a certain street. By the nature of the street (Highway 99), we realized that perhaps it was too outdated, so we searched for a better service. After failing to find one, we decided to pivot to a different approach: using Google Maps' API to get street addresses from coordinates. Luckily, we found this out after having accomplished our Week 2 plan, but in the end I had to scrap my UTM files since they would not be used anymore.

After changing the approach, we kept our original goal of getting a working program by the end of the week, but it was important to note (I may have forgotten to mention this in the meeting) that since Mapuana was already working on a Flask interface since the start, the time we had reserved in Week 4 for improving the interface could be used if any problems arose.

So, after Brandon switched to working with the Google Maps API, I shifted to building and trying to automate tests for the program. I decided these would be independent from the Flask program, so I prepared the testing file outside of the source code. I also tried to continue on the turn direction detection with UTM, but after realizing that the input and function structure were dependent on the output of the turn detection file that Brandon scrapped, I was unsure how to proceed.

### Week 4

At this point, we have mostly had a working program, so we started (over the weekend of Week 3) to focus more on documentation. But then we realized that most of the documentation would have to be written once the program was entirely structured, to best explain everything. So I started updating the README file and the Programmer Documentation initially, expecting to be able to flesh them out more once the program was ready.

On Wednesday, we had a very long meeting to ensure that all bugs were addressed and the program was runnable. Personally I think we were behind schedule at this point, since I still needed to ensure our tests worked fine. We had been testing directly against routes, but I wanted to make it easy for anyone running the program to be able to generate a comparable cue sheet. So I fetched some files from the web to test, and generate a comparable output.

I also decided to scrap the UTM turn calculation file, and decided to only push the distance calculation functions I wrote in case any of them would be useful to potential expanders or modifiers.

On the last two days, I realized that sometimes, one test was not working to 100% accuracy. I then modified it to account for that, and we documented that sometimes the directions trip up when they reach a weird point. We also began trying to account for possibilities of the program crashing.

# Mapuana Maka

### Week 1

We had our initial meeting where we discussed our roles and possible routes we could take for the project. I had volunteered to work on and develop the use interface. First, I had to spend a lot of time familiarizing myself with the different Python applications we could use for the user interface. I didn't really know where to begin looking, but I had heard of Tkinter which could be used as the GUI for the project. During this first week, I had spent quite a bit of my time reading the documentation for Tkinter and learning how to implement it within our program. I had began drafting and implementing a rough outline of the upload portion using Tkinter. We then decided to switch from Tkinter to Flask because of it seemed better to use than our former option. I had to completely shift into learning another tool which proved to be a little difficult to understand at first and still is to some extent. However, I was able to get an initial upload method working. I was able to get flask to run an upload form in which the user could select their desired file although I had a lot of difficulties with the paths like the one for the uploads folder. My goal for this week was to get the user's file to a destination that Brandon's function could then be able to open and read.

### Week 2

It has been difficult understanding the syntax of Flask so I had to do a lot of reading and watching videos for building environments. This week I worked on cleaning up my code and implementing more restrictions in terms of security and validating the input. I wanted to restrict the input to only gpx files so now the user can only upload a file with the gpx extension. I worked on expanding the user interface to integrate the GPX parse code to read the file so now we are able to get the user input and read from that file. I also learned more about the different folders that Flask uses like the static and templates folder which you can put your html pages and images. So I had started separating the pages from the return at the end of the functions to the templates folder where I have the index page and the display page. At this point we have been working on converting the tracks from the gpx file into directions so I have been working on how to get that output onto the html page. We have been having problems with the API and getting it to read the coordinates so I have been working on creating a placeholder for whatever values that will be passed back.

### Week 3

We have changed the API we initially decided to use from the Texas university one to the Google API. Most of this week was spent debugging my portion of the code while the rest of the group was working on how to convert the coordinates and using the new API. I had decided to create a requirements file to easily install all the dependencies which is nice because it makes things a lot simpler for the user. Once we were able to get the correct output from the API, I had to work on integrating it with the Flask application. Max had created a file to execute and convert the gpx file that we can call to condense and use all the functions from the different files. When I was trying to integrate it into my part of the program, I kept getting errors and it wasn't getting any output onto the display page. While we worked on trying to get the execute to run properly, I had to also make sure we the Google image on our page to display that we were using their API. Initially I thought it wasn't getting to the static path and putting the picture on the HTML page so I spent time debugging that portion. 

### Week 4

This week we spent a lot of time reworking our code and cleaning up our repo. We were still having difficulties with the display.html and getting the correct output. The execute file that we were calling in the app.py was not running correctly and we kept getting a server error when it was trying to go to the display page. The image I had put in the HTML page also wasn't showing up onto the page which was frustrating because I had fiddled with the static folder path and tried different approaches to displaying the image, but none of them would work. It had turned out that it was displaying the image, it just wasn't shown because the background of the page was the same color. It was so simple that it was so ridiculous that I had overlooked something so minimal and tried all these different options I found online. Once I chose a different picture with a different color scheme, it was time to work on the execute output. We had decided to move the execute function directly into the app.py so it could be called directly from the upload_file function. Brandon had to do some further modifications of the execute function and the findTurns file, but once that was figured out we were able to get the directions formatted to the display page. 
