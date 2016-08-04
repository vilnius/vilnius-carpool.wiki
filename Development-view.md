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

[![](https://github.com/vilnius/vilnius-carpool/raw/develop/docs/wireframe/0.1.14/match-request-confirm.png)](https://github.com/vilnius/vilnius-carpool/raw/develop/docs/wireframe/0.1.14/match-request-confirm.png)

1. [Do we need Requests tab](https://github.com/vilnius/vilnius-carpool/issues/194)

2. [Do we need Drive and Ride tabs in My Trips](https://github.com/vilnius/vilnius-carpool/issues/195)

3. [TripInfo component - we need to agree what to show on map and below it](https://github.com/vilnius/vilnius-carpool/issues/177)

## YourRide

## YourDrive

## RequestRide

## ConfirmDrive 

ConfirmRide shows your drive and requesting rider. The difference from YourDrive is that YourDrive might be recurrent - confirmation should be done on specific drive.

[DriveConfirm screen should show icon of the rider #172](https://github.com/vilnius/vilnius-carpool/issues/172)

4. Do we need DriveConfirm screen? - (gavus notificationa kad kažkas requestiną ride vienas iš mygtukų confirm iškart paconfirmina tripą. Tam alternatyva spausti review. Klausimas kur nuveda mygtukas review. Manau kad paspaudus review  puikiai tinka YourDrive screenas, papildomo DriveConfirm screeno nereikia. Recurring trip atveju, gal tiesiog paspaudus review galima rodyti DriveConfirm screeną su tripo statusu būtent tą dieną?)

# Test cases

[uc8.1 Post the trip](https://github.com/vilnius/vilnius-carpool/blob/master/src/tests/cucumber/features/uc8-post-trip.feature)

[uc3 Search for the trip](https://github.com/spastai/vilnius-carpool/blob/master/src/tests/cucumber/features/uc3-trip-seach.feature)

# Concept diagram

[![](https://github.com/vilnius/vilnius-carpool/blob/master/docs/umlPics/5cc-components.png)](https://github.com/vilnius/vilnius-carpool/blob/master/docs/umlPics/5cc-components.png)