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

[![](https://raw.githubusercontent.com/vilnius/vilnius-carpool/develop/docs/wireframe/0.1.14/match-request-confirm.png)](https://raw.githubusercontent.com/vilnius/vilnius-carpool/develop/docs/wireframe/0.1.14/match-request-confirm.png)

1. Do we need Requests tab (Pagal idėją driveris įvedą tripą ir laukia notifications, ne jo darbas ieškoti riderių)
2. Ištrinti My Trips lange Drive ir Ride tabus - Mažiau screenų/clickų. O vistiek beveik niekas neturės vienu metu sukūręs >5 aktyvių Rides + Drives. (Beje šiaip pastebėjimas manau per mažai mes koncentruoti į naujai atėjusio žmogaus UX, o būtent tai turėtų būti prioritetas)
3. TripInfo screenai - Dalykai kuriuos reikia susitarti: Kokie kelionės taškai pažymėti žemėlapyje (ir analogiškai po juo), kokio žmogaus paveiksliuką rodom ir ką rodom po TripInfo
 3.1 YourRide:
   - Picture - Driver
   - Trip points - Your start point, stop where you join trip, stop where you leave trip, your finish point
   - Stuff at bottom - Leave Ride button? Information about other passengers?
 3.2 RideRequest:
   - Picture - Driver
   - Trip points - If your trip start and end points not known then it should show trip start point, end point and all stops else same as RideRequest
   - Stuff at bottom - Request Ride button. Something else?
 3.3 YourDrive:
   - Picture - Your own picture?
   - Trip points - Trip start point, end point and all stops where you have to pick up people (both confirmed and requests, maybe show different colors for confirmed and requests, maybe show numbers next to stops how many people you need to pick up?)
   - Stuff at bottom - List of all confirmed people? List of all requests with accept/reject buttons?
   - What happens when drive is not recurring?


## YourRide

## YourDrive

## RequestRide

## ConfirmDrive 

ConfirmRide shows your drive and requesting rider. The difference from YourDrive is that YourDrive might be recurrent - confirmation should be done on specific drive.
[172](https://github.com/vilnius/vilnius-carpool/issues/172)

4. Ar reikia DriveConfirm screeno - gavus notificationa kad kažkas requestiną ride vienas iš mygtukų confirm iškart paconfirmina tripą. Tam alternatyva spausti review. Klausimas kur nuveda mygtukas review. Manau kad paspaudus review  puikiai tinka YourDrive screenas, papildomo DriveConfirm screeno nereikia. Recurring trip atveju, gal tiesiog paspaudus review galima rodyti DriveConfirm screeną su tripo statusu būtent tą dieną?

# Test cases

[uc8.1 Post the trip](https://github.com/vilnius/vilnius-carpool/blob/master/src/tests/cucumber/features/uc8-post-trip.feature)

[uc3 Search for the trip](https://github.com/spastai/vilnius-carpool/blob/master/src/tests/cucumber/features/uc3-trip-seach.feature)

# Concept diagram

[![](https://github.com/vilnius/vilnius-carpool/blob/master/docs/umlPics/5cc-components.png)](https://github.com/vilnius/vilnius-carpool/blob/master/docs/umlPics/5cc-components.png)