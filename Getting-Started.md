# Adding invitation maps
In all of the following instructions, Template is just a placeholder for your own map names and such.

## Initializing the map
The following method must be called somewhere, and only once. Generally via a StageManager or Passive in the OnWaveStart() method is recommended.

`CustomMapHandler.InitCustomMap("Template", new TemplateMapManager());`

## Adding the map to your stage
In the StageInfo.xml, you need to add the following line in the stage definition.

`<MapInfo>Template</MapInfo>`