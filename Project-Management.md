This page provides an overview of the way the project was managed throughout its development.

### Starting

The initial idea for the project was to do binary search on a list of points/coordinates: performing reverse geocoding on two points, then using binary search to do the same on smaller sets of points, until the point where the turn occurred was found. To do this, we intended to use a reverse geocoding service that gave us the addresses, and we were going to use UTM coordinates to calculate the turns.

### Meeting a Roadblock

Our initial choice of reverse geocoding services was Open Route Service, as they were completely free to use. After the first week, though, we realized that Open Route Service was not working as well as we would have liked. It seemed to not have been updated for a while, and thus had issues finding roads that were fairly major, such as Highway 99. At this point, we decided to switch to using Google maps as our api provider. The downside of using Google, was we now had a limit to how many requests we could make. Binary searching would require a good amount of requests per gpx to cue sheet conversion, and that could mean quickly running out of our limit. So to solve this problem we started to look into abandoning the binary search approach, in favor of using the routing service approach. Discovering how much easier it was to get directions, combined with how many less requests the direction service route required, sealed our decision to change approaches.

### New Approach

So, we decided to scrap our files for the first approach and pivoted. The main problem we had to tackle with this new approach was how to guarantee the directions we get from Google, match up with the route the user provided. To tackle this we utilized waypoints, taking points from the gpx track and telling Google the route must go through those points. This works great, but Google limits each request to 25 waypoints max, so we ended up having to split a track into multiple requests, that we splice together at the end. Which is the solution we have now.  

Simultaneously, we started to learn Flask, to create the user interface. Initially it started as a backup idea for if we had enough time to implement it, but at seeing how high the other groups were shooting, we decided to up our game as well, and go for a Flask implementation, with a simple command line interface as a last resort. We encountered many issues due to our group having little to no previous experience with Flask, such as how to upload files, the best way to execute functions, etc... But we now have a two page Flask application that meets our needs, and serves as a nice user interface for the application.

### Polishing and Debugging

There were a few bugs with our new implementation(mainly improper calls to Google, such as erroring out if a segment had no waypoints), and it appeared that there were some instances in which Google was not being entirely effective(routes that used trails Google did not know of). While we were fixing these problems, we also began dedicating some time to cleaning up the repository, and building some tests for the source code. That way, things would be more organized and it would easier to check if the source code was working properly. We now have a much more organized repository, as well a full suite of tests for our program, to ensure we solved most of the bugs.