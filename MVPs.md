# MVP List

"themeCamp", a _HipCamp_ clone, is a website for users to search for and explore 'theme camps' they might want to visit while at Burning Man. Users can leave reviews, see what amenities each camp has to offer, and make reservations to plan their visit.  

## Hosted on `Heroku`

## Authentication
* Users can sign-up, login, and logout.
* Users can also use the demo-user login to explore the site without signing up.
* Users not logged in are presented with a splash page showing:
> - A search feature
> - A list of the available camps
> - A map of the Playa where each camp is located
> - A list of the 10 most popular camps
* Logged in users are directed to their home page which displays the camps they've gone to or want to visit
* Logged out users are directed to the logged-out splash page

## Camps
* All users can view a specific camp's home page
* A logged-in user will be able to book a reservation from that camp's page
* A logged-in user can leave a review on the camp's page

## Reviews
* Allow logged in users to write a review for a camp of their choosing
* Submitting the review adds it to the Reviews for that camp and redirects them to that camp's page
* Logged out users will be redirected to the login page if they try to write a review

## Reservations
> - Logged in users can book their reservation to visit a camp
> - Logged in users can edit their reservation (day/time) up to 12 hours before reservation day & time

## ** Bonus Features **
> * Burning Man's map using Google Maps API with pins dropped at each camp location that will link it to that camp's home page
> * AWS connection for 3rd-party image hosting