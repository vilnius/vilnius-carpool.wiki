Development view is described in UML way, increasing implementation details through following views:
* Use cases
* States, representing workflow

# Use cases

In order to make tests / implementation usecases are extracted from [[Functional view]]

[![](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/2uc-trips.png)](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/2uc-trips.png)

# System use cases

Business use cases above are augmented with system use cases 

[![](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/2ucs-trips.png)](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/2ucs-trips.png)

# View states - wireframe

![](https://raw.githubusercontent.com/vilnius/vilnius-carpool/develop/docs/wireframe/0.1.14/match-request-confirm.png)

## YourRide

## YourDrive

## RequestRide

## ConfirmDrive 

ConfirmRide shows your drive and requesting rider. The difference from YourDrive is that YourDrive might be recurrent - confirmation should be done on specific drive.
[172](https://github.com/vilnius/vilnius-carpool/issues/172)

# Test cases

[uc8.1 Post the trip](https://github.com/vilnius/vilnius-carpool/blob/master/src/tests/cucumber/features/uc8-post-trip.feature)

[uc3 Search for the trip](https://github.com/spastai/vilnius-carpool/blob/master/src/tests/cucumber/features/uc3-trip-seach.feature)

# Concept diagram

[![](https://github.com/vilnius/vilnius-carpool/blob/master/docs/umlPics/5cc-components.png)](https://github.com/vilnius/vilnius-carpool/blob/master/docs/umlPics/5cc-components.png)