gtfs-server is a django based web application for handling gtfs data.

It provides a REST API to query gtfs data.

## API ENDPOINTS

Feeds:

* `/api/feeds/`
* `/api/feeds/<feed-id>/`
* `/api/feeds-info/`
* `/api/feeds-info/<feed-id>/`


Agencies:

* `/api/agencies/<agency-id>/`
* `/api/feeds/<feed-id>/agencies/`
* `/api/feeds/<feed-id>/agencies/<agency-id>/`


Services:

* `/api/feeds/<feed-id>/services/` 
* `/api/feeds/<feed-id>/services/<service-id>/` (shows also service dates for this service)


Services Dates:

* `/api/feeds/<feed-id>/services/<service-id>/service_dates/`: service dates for a service
* `/api/feeds/<feed-id>/service_dates/`: service dates for a feed (all services)


Routes:

* `/api/feeds/<feed-id>/routes/`
* `/api/feeds/<feed-id>/routes/<route-id>/`
* `/api/feeds/<feed-id>/routes.geojson/`
* `/api/feeds/<feed-id>/routes.geojson/<route-id>/`


Trips:

* `/api/feeds/<feed-id>/routes/<route-id>/trips/`: trips for a route
* `/api/feeds/<feed-id>/trips/`: trips for a feed (all routes)


Stops

* `/api/feeds/<feed-id>/stops/`
* `/api/feeds/<feed-id>/stops/<stop-id>/`
* `/api/feeds/<feed-id>/stops.geojson/`
* `/api/feeds/<feed-id>/stops.geojson/<stop-id>/`


