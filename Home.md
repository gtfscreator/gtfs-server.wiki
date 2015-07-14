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
* `/api/feeds/<feed-id>/services/<service-id>/`

Routes:

* `/api/feeds/<feed-id>/routes/`
* `/api/feeds/<feed-id>/routes/<route-id>/`
* `/api/feeds/<feed-id>/routes.geojson/`
* `/api/feeds/<feed-id>/routes.geojson/<route-id>/`

Stops

* `/api/feeds/<feed-id>/stops/`
* `/api/feeds/<feed-id>/stops/<stop-id>/`
* `/api/feeds/<feed-id>/stops.geojson/`
* `/api/feeds/<feed-id>/stops.geojson/<stop-id>/`


