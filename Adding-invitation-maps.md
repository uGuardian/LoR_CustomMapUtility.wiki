# Adding invitation maps
In all of the following instructions, "Template" is just a placeholder for your own map names and such.

## Setting up the stage folder
TBD

## Initializing the map
The following method must be called somewhere, and only once. Generally via a StageManager or Passive in the OnWaveStart() method is recommended.

```cs
CustomMapHandler.InitCustomMap("Template", new TemplateMapManager());
```

## Adding the map to your stage
In the StageInfo.xml, you need to add the following line in the stage definition.

```xml
<MapInfo>Template</MapInfo>
```

So, for example:

```xml
<Stage id="1">
    <MapInfo>Template</MapInfo>
</Stage>
```

## Setting up the stage manager
The template already has a fully functional stage manager, regardless...

```cs
public class TemplateMapManager : CustomMapManager {
    protected internal override string[] CustomBGMs {
        get {
            // Put the file name of your BGM here, you don't need the full path.
            return new string[] {"MyBGM.mp3"};
        }
    }
}
```

CustomBGMs is just a string with the name of your BGM. If you put multiple strings in it'll change between them based on emotion level. (Maxes out at 3)
The InitializeMap that's included changes the filter at the edge of the screen not not exist, you'll usually want this.