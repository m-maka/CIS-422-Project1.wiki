This page provides an overview of the way the project was managed throughout its development.

### Starting

The initial idea for the project was to do binary search on a list of points/coordinates: performing reverse geocoding on two points, then using binary search to do the same on smaller sets of points, until the point where the turn occurred was found. To do this, we intended to use a reverse geocoding service that gave us the addresses, and we were going to use UTM coordinates to calculate the turns.

### Meeting a Roadblock

After the first week, we realized that the service we were trying to use was not working as well as we would have liked. It seemed to not have been updated for a while. At this point, we decided to abandon the binary search approach in favor of using a routing service.

### New Approach

We decided to scrap our files for the first approach and pivoted. We decided we would use the Google Maps API as our routing service, so then we proceeded to work with that.

In the meantime, we had started to try Flask to create the user interface. Initially it started as a backup idea in case we had enough time to implement it, but at this point we decided to shoot for a Flask implementation, and have a simple command line interface as a last resort.

### Polishing and Debugging

There were a few bugs with our new implementation, and it appeared that there were some instances on which Google was not being entirely effective. While we were fixing these problems, we also began dedicating some time to clean up the repository, and building some tests for the source code. That way, things would be more organized and it would not be too hard to check if the source code is working properly.