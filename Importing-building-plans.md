### Labeling
In case you have an image of a building plan, you will want to import it as polygons with real-world coordinates.
For that, you can use JOSM and follow this tutorial (https://2020.foss4g-oceania.org/hubs/perth/assets/presos/Nimalika%20Fernando%20-%20Let%27s%20map%20indoors:%20starting%20indoor%20mapping%20with%20OSM.pdf)

There is also a video explanation of the whole setup:
https://youtu.be/Q4Fyd5DQZpA

The output then looks like this:
``` xml
<?xml version='1.0' encoding='UTF-8'?>
<gpx version="1.1" creator="JOSM GPX export" xmlns="http://www.topografix.com/GPX/1/1"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.topografix.com/GPX/1/1 http://www.topografix.com/GPX/1/1/gpx.xsd">
  <metadata>
    <time>2021-12-09T13:39:15.038412Z</time>
    <bounds minlat="52.393973" minlon="13.131975" maxlat="52.3942676" maxlon="13.1325369"/>
  </metadata>
  <trk>
    <name>HS 3</name>
    <trkseg>
      <trkpt lat="52.39424529105" lon="13.13197497245">
      </trkpt>
      <trkpt lat="52.39425511155" lon="13.13216574457">
      </trkpt>
      <trkpt lat="52.39423935783" lon="13.1321680915">
      </trkpt>
      <trkpt lat="52.39423894864" lon="13.13216373291">
      </trkpt>
      <trkpt lat="52.39410719002" lon="13.1321821731">
      </trkpt>
      <trkpt lat="52.3941054509739" lon="13.132140598859435">
      </trkpt>
      <trkpt lat="52.39410872448395" lon="13.132140431217495">
      </trkpt>
      <trkpt lat="52.394108740636504" lon="13.132140284539737">
      </trkpt>
      <trkpt lat="52.39410510807157" lon="13.132051922451973">
      </trkpt>
      <trkpt lat="52.39410268895" lon="13.13199307736">
      </trkpt>
      <trkpt lat="52.39424529105" lon="13.13197497245">
      </trkpt>
    </trkseg>
  </trk>
  {... other rooms}
</gpx>
```

### Exporting
- After labeling you can export your points as .gpx file
### Importing
- Place your .gpx file in app/assets/data
- Run `rails runner app/helpers/import_gpx.rb <file name>` from project folder (e.g. `rails runner app/helpers/import_gpx.rb importBuilding1.gpx`)
- With the import script you can only import one building floor at a time (which must be labeled in one gpx file)
- You can generate geojson from persisted data with `indoor#json` action and check the geojson on [geojson.io](https://geojson.io)
