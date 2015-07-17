gtfs-server is a django based web application for handling gtfs data.

It provides a REST API to query gtfs data.

## API ENDPOINTS
### ENTITIES API

#### Global through all GTFS on Server:

### Agency
* `/api/agencies/`
* `/api/agencies/{pk}/`

### Stops
* `/api/stops/`
* `/api/rstops/{pk}/`

* `/api/stops-active/{year}-{month}-{day}/`
* `/api/stops-active-today/`

* `/api/stops-near/{x}/{y}/`
* `/api/stops-near.geojson/{x}/{y}/`

### Routes
* `/api/routes/`
* `/api/routes/{pk}/`

### Trips
* `/api/trips/`
* `/api/trips/{pk}/`

* `/api/trips-active/{year}-{month}-{day}/`
* `/api/trips-active-today/`

### Stop_times
* `/api/stop-times/`
* `/api/stop-times/{pk}/`

### Calendar
* `/api/services/`
* `/api/services/{pk}/`

* `/api/services-active/{year}-{month}-{day}/`
* `/api/services-active-today/`

### Calendar_dates
* `/api/service-dates/`
* `/api/service-dates/{pk}/`

### feed_info
* `/api/feeds-info/`
* `/api/feeds-info/{pk}/`


### TODO

Shapes, fare_attributes, fare_rules, frequencies, transfer, 

### Other (non le ho capite)
* `/api/trajectories/{year}-{month}-{day}:{hour}/{bbox}/`
* `/api/trajectories-now/{bbox}/`
* `/api/trajectories-today/{hour}/{bbox}/`



#### Detail on specific Feed:
* `/api/feeds/'
* `/api/feeds/{pk}/'
* `/api/feeds/{feed_pk}/agencies/'
* `/api/feeds/{feed_pk}/agencies/{agency_id}/'
* `/api/feeds/{feed_pk}/routes/'
* `/api/feeds/{feed_pk}/routes/_rtype/'
* `/api/feeds/{feed_pk}/routes/{route_id}/'
* `/api/feeds/{feed_pk}/routes.geojson/'
* `/api/feeds/{feed_pk}/routes.geojson/{route_id}/'
* `/api/feeds/{feed_pk}/stops/'
* `/api/feeds/{feed_pk}/stops/{stop_id}/'
* `/api/feeds/{feed_pk}/stops.geojson/'
* `/api/feeds/{feed_pk}/stops.geojson/{stop_id}/'
* `/api/feeds/{feed_pk}/stop-times/'
* `/api/feeds/{feed_pk}/stop-times/{pk}/'
* `/api/feeds/{feed_pk}/services/'
* `/api/feeds/{feed_pk}/services/{service_id}/'
* `/api/feeds/{feed_pk}/service-dates/'
* `/api/feeds/{feed_pk}/service-dates/{pk}/'
* `/api/feeds/{feed_pk}/trips/'
* `/api/feeds/{feed_pk}/trips/{trip_id}/'
* `/api/feeds/{feed_pk}/services/{service_service_id}/service-dates/'
* `/api/feeds/{feed_pk}/services/{service_service_id}/service-dates/{pk}/'
* `/api/feeds/{feed_pk}/routes/{route_route_id}/trips/'
* `/api/feeds/{feed_pk}/routes/{route_route_id}/trips/{trip_id}/'
* `/api/feeds/{feed_pk}/stops/{stop_stop_id}/stop-times/'
* `/api/feeds/{feed_pk}/stops/{stop_stop_id}/stop-times/{pk}/'
* `/api/feeds/{feed_pk}/trips/{trip_trip_id}/stop-times/'
* `/api/feeds/{feed_pk}/trips/{trip_trip_id}/stop-times/{pk}/'
* `/api/feeds/{feed_pk}/stops-near/{x}/{y}/'
* `/api/feeds/{feed_pk}/stops-near.geojson/{x}/{y}/'
* `/api/feeds/{feed_pk}/services-active/{year}-{month}-{day}/'
* `/api/feeds/{feed_pk}/services-active-today/'
* `/api/feeds/{feed_pk}/trips-active/{year}-{month}-{day}/'
* `/api/feeds/{feed_pk}/trips-active-today/'
* `/api/feeds/{feed_pk}/stops-active/{year}-{month}-{day}/'
* `/api/feeds/{feed_pk}/stops-active-today/'
* `/api/feeds/{feed_pk}/stops/{stop_stop_id}/stop-times-active/{year}-{month}-{day}/'
* `/api/feeds/{feed_pk}/stops/{stop_stop_id}/stop-times-active-today/'
* `/api/feeds/{feed_pk}/stop-times-active/{year}-{month}-{day}/'
* `/api/feeds/{feed_pk}/stop-times-active-today/'



***


### Use note & Example

Stops search show stops with distance from a given point less than a given radius, in km (defaults to 1km)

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






