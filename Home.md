# RoadNet
RoadNet simulates an active network of cars. 

## Features 
* Road Network built up from Roads
* Roads built from road Segments
* Road Segments contain a coordinate pair
* Coordinate built from an x,y pair

# Definitions
## Road Network
* Network is a collection of Roads
## Road
* Road is an ordered list of Segments.  Segments are order from starting point to ending point of the next segment.   
* Road-List-Index is a collection of indices linking this road to one or more other Roads
## Segment
* Segment is a starting Coordinate and an ending Coordinate i.e., a vector
* Occupied is the state having a car on or recently on this segment of road.
* Traffic-Speed is the speed of the car occupying this road segment
## Coordinate
A Coordinate is an x and y pair in a coordinate system
## Road-Link
Road-Link is a connection between a Road and the next Road in the Network i.e., links the end of a road to the begin of the next road.
## Network-Road-Links
Network-Road-Links is a list of all the Road-Links found in a Network.     
## Driver
* State-of-Mind is the driver’s state of mind characterized by a number between 0 and 1. i.e., distracted to alert (0.0 to 1.0) . 
## Velocity
Velocity is the distance travelled along a road-segment for the duration of one frame of the animation i.e., 1/60th of a second.
Vx is velocity in the x direction
Vy is velocity in the y direction
## Car
## Driver
The Driver provides a behavioral model from which the speed of the Car is determined
## Road-Network
The road system in which this Car is expected to navigate
Current-Road
The road on which this car is currently traversing.
## Current-Segment
Current-Segment is the road segment on which the Car is currently traversing. Current-Segment is the first segment of this Car’s tail.
## Tail
Road Segments occupied by this Car
The First or Current-Segment
The Last Segment
## Speeds
Psychological-Speed is the speed derived from the Driver’s State-of-Mind and the Current-Road’s speed limit.  Applies to open road driving.
Traffic-Speed is the speed of the Car immediately in front of this Car.
## Velocity
The expected distance to travel along the Current-Segment at this Car’s current-speed.