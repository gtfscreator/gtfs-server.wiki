gtfs-server is a django based web application for handling gtfs data.

It provides a REST API to query gtfs data.

## API ENDPOINTS
### ENTITIES API

#### Feeds:

* `/api/feeds/`
* `/api/feeds/<feed-id>/`
* `/api/feeds-info/`
* `/api/feeds-info/<feed-id>/`


#### Agencies:

* `/api/agencies/<agency-id>/`
* `/api/feeds/<feed-id>/agencies/`
* `/api/feeds/<feed-id>/agencies/<agency-id>/`


#### Services:

* `/api/feeds/<feed-id>/services/` 
* `/api/feeds/<feed-id>/services/<service-id>/` (shows also service dates for this service)


#### Services Dates:

* `/api/feeds/<feed-id>/services/<service-id>/service_dates/`: service dates for a service
* `/api/feeds/<feed-id>/service_dates/`: service dates for a feed (all services)


#### Routes:

* `/api/feeds/<feed-id>/routes/`
* `/api/feeds/<feed-id>/routes/<route-id>/`
* `/api/feeds/<feed-id>/routes.geojson/`
* `/api/feeds/<feed-id>/routes.geojson/<route-id>/`
* `/api/feeds/<feed-id>/routes/_rtype`: get the values of the field "rtype" present in db for a given feed.


#### Trips:

* `/api/feeds/<feed-id>/routes/<route-id>/trips/`: trips for a route
* `/api/feeds/<feed-id>/trips/`: trips for a feed (all routes)


#### Stops

* `/api/feeds/<feed-id>/stops/`
* `/api/feeds/<feed-id>/stops/<stop-id>/`
* `/api/feeds/<feed-id>/stops.geojson/`
* `/api/feeds/<feed-id>/stops.geojson/<stop-id>/`

### SEARCH API
#### Stops search
Show stops with distance from a given point less than a given radius, in km (defaults to 1km)

* `/api/stops-near/<x>/<y>/[?radius=<radius>][&feed=<feed-id>]`: lists all stops near (x,y), with distance less than radius (in km, default=1), optionally filtering by feed id.
* `/api/stops-near.geojson/<x>/<y>/[?radius=<radius>][&feed=<feed-id>]`: same as previous, with geojson results (not paginated)

   examples: 
   * http://gtfs.inmagik.com/api/stops-near.geojson/9.2/45.483333/?radius=1
   * http://gtfs.inmagik.com/api/stops-near.geojson/9.2/45.483333/?radius=1&feed=2


#### Active services
Show services active on a particular date
* `/api/services-active/<year>-<month>-<day>/[?feed=<feed-id>]`

#### Active trips
Show trips active on a particular date (trips which service is active)

* `/api/trips-active/<year>-<month>-<day>/[?service__feed=<feed-id>]`

