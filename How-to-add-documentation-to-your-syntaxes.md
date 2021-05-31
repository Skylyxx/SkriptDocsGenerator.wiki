## How to add documentation to your syntaxes

**SkriptDocsGenerator** use [Skript's annotations](https://skripthub.net/tutorials/11) to generate documentation. There is a complete example of using annotations (From [SkDynmap's EffCreateArea](https://github.com/Skylyxx/skdynmap/blob/master/src/main/java/fr/skylyxx/skdynmap/skript/effects/EffCreateArea.java)):
```java
@Name("Create area")
@Description("Create an area and show it on the map")
@Since("1.1")
@Examples("command /createarea:\n" +
        "\ttrigger:\n" +
        "\t\tcreate area from new area named \"Hello World\" with description \"Hi !\" at {pos-1} and {pos-2}\n" +
        "\t\tsend \"Area created !\"")
@RequiredPlugins("dynmap")
```
This will output in the JSON file:
```json
{
  "effects": [
    {
    ...
      "id": "EffCreateArea",
      "name": "Create area",
      "description": [
        "Create an area and show it on the map"
      ],
      "patterns": [
        "create area [from] %areabuilder%"
      ],
      "examples": [
        "command /createarea:\n\ttrigger:\n\t\tcreate area from new area named \"Hello World\" with description \"Hi !\" at {pos-1} and {pos-2}\n\t\tsend \"Area created !\""
      ],
      "since": [
        "1.1"
      ],
      "requiredPlugins": [
        "dynmap"
      ]
    },
    ...
  ],
  ...
}
```

***

### However, generating documentation for events or classinfos, is a little bit different.
For events and classinfos, documentation is defined during syntax registering.

<details>
<summary>Events</summary>

```java
Skript.registerEvent("SkDynmap render", SimpleEvent.class, EventRender.class,"[[sk]dynmap] [map] render")
    .description("Called each time the SkDynmap layer is rendered. Cancellable event.")
    .since("1.2")
    .examples("on render:" +
            "\tif {skdynmap-disable} is true:" +
            "\t\tcancel event" +
            "\t\tsend \"The render event has been cancelled !\" to console")
    .requiredPlugins("dynmap");
```
This will output in the JSON file:
```json
{
  ...
  "events": [
    ...
    {
      "id": "EventRender",
      "name": "On SkDynmap render",
      "description": [
        "Called each time the SkDynmap layer is rendered. Cancellable event."
      ],
      "patterns": [
        "[[sk]dynmap] [map] render"
      ],
      "examples": [
        "on render:\tif {skdynmap-disable} is true:\t\tcancel event\t\tsend \"The render event has been cancelled !\" to console"
      ],
      "since": [
        "1.2"
      ],
      "requiredPlugins": [
        "dynmap"
      ]
    },
    ...
  ],
  ...
}
```
</details>

<details>
<summary>Classinfos</summary>

```java
Classes.registerClass(new ClassInfo<>(DynmapArea.class, "dynmaparea")
    .user("(dynmap )?area")
    .name("SkDynmap DynmapArea")
    .description("SkDynmap's DynmapArea object")
    .since("1.0-beta02")
    .parser(new Parser<DynmapArea>() {...}));
```
This will output in the JSON file:
```json
{
  ...
  "types": [
    ...
    {
      "id": "dynmaparea",
      "name": "SkDynmap DynmapArea",
      "description": [
        "SkDynmap's DynmapArea object"
      ],
      "patterns": [
        "dynmaparea"
      ],
      "since": [
        "1.0-beta02"
      ]
    },
    ...
  ]
}
```
</details>

