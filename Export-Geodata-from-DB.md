If you want to export building related data from your db (e.g. after osm import) run
`bundle exec rake export:export_to_seeds` for

 * retrieving Point, PointOfInterest, Polyline, Wall, Room and Building recorfs from db
* logging corresponding create statements