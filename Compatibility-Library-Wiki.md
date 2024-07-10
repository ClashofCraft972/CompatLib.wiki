The Compatibility Library mod is a library that aims to allow interconnectivity between mods and allow mods to have informations that were impossible to collect before. It adds a brand new tag system like Minecraft, you can suggest and check the existing tags name in this [google folder](https://drive.google.com/drive/folders/1ZujH5DYTK7tPxhyR9ZLuF5tNTtis5KX2?usp=sharing).

In this page, you'll find all the info to use the Comptability Library mod.

> [!IMPORTANT]
> In case of any problem, suggestion, message me (@ClashofCraft972) on Discord or open an [issue](https://github.com/ClashofCraft972/CompatLibs/issues).

> [!NOTE]
> All the nil uuids in this Wiki are for random uuids example (`"00000000-0000-0000-0000-000000000000"`)

# How to configure your mod to enable the Compatibility Library 

## Add the Compatibilty library to your mod dependancy

This will install automaticly the library to the player game when they use your mod.

### If you use the Mod Tool

Install [`description.json`](https://github.com/ClashofCraft972/CompatLibs/blob/main/Compatibility%20Library/description.json) and put it in a folder (the name is not important but it must be in its folder alone) in your local mod folder (in `Users\<your_username>\Appdata\Roaming\Scrap Mechanic\User\user_<your_id>\Mods`).
When uploading your mod, in dependency, check the box near Compatibilty Library :

![image](https://github.com/ClashofCraft972/CompatLibs/assets/56555151/b7caa257-08b5-4c03-ae26-bf576ecc7ec8)

### If you don't use the Mod Tool

Write this in your dependencies in `description.json` : 
```lua
{
"fileId" : 3055543525,
"localId" : "8ec0b0e1-b0ab-4f34-ae1c-59ad47c6e5ec",
"name" : "Compatibility Library"
}
```

## Enable the library in your lua file

To enable the library's functions and variables in your lua file, just write this at the start of your lua file (it could make a little lag spike) :
```lua
dofile( "$CONTENT_8ec0b0e1-b0ab-4f34-ae1c-59ad47c6e5ec/Scripts/Compatibility.lua" )
```

To enable all the `sm.gameData` variables and the linked functions (like `CompatLibs.playPipeTransferEffect()`), write the next 3 lines of code at the start of your `ShapeClass.server_onFixedUpdate()` and all the pipe system data will be stored in `self.pipeNetwork` :
```lua
if self.shape:getBody():hasChanged(sm.game.getCurrentTick()-1) or self.pipeNetwork == nil or next(self.pipeNetwork) == nil then
	CompatLibs.PipeNetwork_onBodyChange( self )
end
```

## Create your tag file

This will be the file in which you register the objects' tags

In your mods, in `Objects`, create a `tags.json`, for the syntax, it must look like this :
```json
{
    "Crafter" :{
        "2af00456-b22e-4743-b338-a91934aba7c5": {"recipe" : "cookbot"},
        "b63c6440-dfc2-4da7-acdb-3c385080b2e4": {"recipe" : "craftbot"},
        "b7571f6f-9d53-44ba-99d2-3b4f05e6fd0f": {"recipe" : "craftbot"},
        "1c83675f-7c77-4cbb-875b-79d4bd46100d": {"recipe" : "craftbot"},
        "c69a7855-d915-4784-af81-d0a8849e458f": {"recipe" : "craftbot"},
        "4fcb4cb8-7623-11ea-bc55-0242ac130003": {"recipe" : "craftbot"},
        "5cb15c93-4fa9-48da-9974-2e95ca6c9e1c": {"recipe" : "refinery"},
        "767a3121-2c31-473c-a5ab-27e188fdd55a": {"recipe" : "dressbot"}
    },
    "AggroUnit" : {
        "04761b4a-a83e-4736-b565-120bc776edb2": {},
        "c3d31c47-0c9b-4b07-9bd4-8f022dc4333e": {},
        "9dbbd2fb-7726-4e8f-8eb4-0dab228a561d": {},
        "fcb2e8ce-ca94-45e4-a54b-b5acc156170b": {},
        "68d3b2f3-ed4b-4967-9d22-8ee6f555df63": {},
        "8984bdbf-521e-4eed-b3c4-2b5e287eb879": {},
        "c8bfb8f3-7efc-49ac-875a-eb85ac0614db": {},
        "9f4fde94-312f-4417-b13b-84029c5d6b52": {}
    }
}
```

## Create Custom recipes 

This use the same system as the Modded Craftbot Recipes gamemode ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2816900681), [Github](https://github.com/QuestionableM/Modded-Craftbot-Recipes/blob/main/README.md))

# Compatibility library mod's Variables

> [!WARNING]
> The vanilla stuff is stored with a nil uuid (`"00000000-0000-0000-0000-000000000000"`)

> [!IMPORTANT]
> All the collected data from the Compatibilty Library is stored in : `sm.localData`

> [!NOTE]
> All the collected data is from the ModDatabase ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2504530003), [Github](https://github.com/TechnologicNick/scrap-mechanic-mod-scraper))


## `sm.localData.ModsIds` **[Table]**

An array of the loaded mods `localId` **[String]**

## `sm.localData.descriptions` **[Table]**

An array of the loaded mods `descriptions` **[Table]**

## `sm.localData.tags` **[Table]**

An array of the loaded mods `tags` **[Table]**

The Table look like this (in json format) :
```json
{
    "Crafter" :{
        "2af00456-b22e-4743-b338-a91934aba7c5": {"recipe" : "cookbot"},
        "b63c6440-dfc2-4da7-acdb-3c385080b2e4": {"recipe" : "craftbot"},
        "b7571f6f-9d53-44ba-99d2-3b4f05e6fd0f": {"recipe" : "craftbot"},
        "1c83675f-7c77-4cbb-875b-79d4bd46100d": {"recipe" : "craftbot"},
        "c69a7855-d915-4784-af81-d0a8849e458f": {"recipe" : "craftbot"},
        "4fcb4cb8-7623-11ea-bc55-0242ac130003": {"recipe" : "craftbot"},
        "5cb15c93-4fa9-48da-9974-2e95ca6c9e1c": {"recipe" : "refinery"},
        "767a3121-2c31-473c-a5ab-27e188fdd55a": {"recipe" : "dressbot"}
    },
    "AggroUnit" : {
        "04761b4a-a83e-4736-b565-120bc776edb2": {},
        "c3d31c47-0c9b-4b07-9bd4-8f022dc4333e": {},
        "9dbbd2fb-7726-4e8f-8eb4-0dab228a561d": {},
        "fcb2e8ce-ca94-45e4-a54b-b5acc156170b": {},
        "68d3b2f3-ed4b-4967-9d22-8ee6f555df63": {},
        "8984bdbf-521e-4eed-b3c4-2b5e287eb879": {},
        "c8bfb8f3-7efc-49ac-875a-eb85ac0614db": {},
        "9f4fde94-312f-4417-b13b-84029c5d6b52": {}
    }
}
```

## `sm.localData.set` **[Table]**

This database store every uuid found in the sets of local game mods.

It check for all these sets :
- `ShapeSets` in `shape`,
- `ToolSets` in `tool`,
- `HarvestableSets` in `harvestable`,
- `KinematicSets` in `kinematic`,
- `CharacterSets` in `character`,
- `ScriptableobjectSets` in `scriptableobject`.

The table looks like this in json format : 
```json
{
	"04733746-4090-4d63-aff1-47dafae506fd" : 
	{
		"ModID" : "00000000-0000-0000-0000-000000000000",
		"setPath" : "$SURVIVAL_DATA/Objects/Database/ShapeSets/warehouse.json",
		"type" : "shape"
	},
	"04761b4a-a83e-4736-b565-120bc776edb2" : 
	{
		"ModID" : "00000000-0000-0000-0000-000000000000",
		"setPath" : "$SURVIVAL_DATA/Character/CharacterSets/robots.json",
		"tags" : 
		{
			"AggroUnit" : {},
			"BotUnit" : {}
		},
		"type" : "character"
	}
}
```

## `sm.localData.recipes` **[Table]**

Generated table of all the games recipes, this include the crafts of all the crafters stored in the `Crafter` tag

The table looks like this in json format :
```json
{
  	"cookbot" : 
	[
		
		{
			"craftTime" : 10.0,
			"ingredientList" : 
			[
				
				{
					"itemId" : "fb0f128c-e607-4c52-9c25-f44dfd2dd95e",
					"quantity" : 1.0
				},
				
				{
					"itemId" : "2c4a2633-153a-4800-ba3d-2ac0d993b9c8",
					"quantity" : 2.0
				},
				
				{
					"itemId" : "bfcfac34-db0f-42d6-bd0c-74a7a5c95e82",
					"quantity" : 2.0
				},
				
				{
					"itemId" : "6d92d8e7-25e9-4698-b83d-a64dc97978c8",
					"quantity" : 1.0
				}
			],
			"itemId" : "54d84731-d9ec-435d-bc9d-d48e0763b1bf",
			"quantity" : 1.0
		}
	],
	"craftbot" : 
	[
		
		{
			"craftTime" : 32.0,
			"ingredientList" : 
			[
				
				{
					"itemId" : "1f7ac0bb-ad45-4246-9817-59bdf7f7ab39",
					"quantity" : 10.0
				},
				
				{
					"itemId" : "f152e4df-bc40-44fb-8d20-3b3ff70cdfe3",
					"quantity" : 2.0
				}
			],
			"itemId" : "8c7efc37-cd7c-4262-976e-39585f8527bf",
			"quantity" : 1.0
		},
		{
			"craftTime" : 32.0,
			"ingredientList" : 
			[
				
				{
					"itemId" : "8aedf6c2-94e1-4506-89d4-a0227c552f1e",
					"quantity" : 10.0
				},
				
				{
					"itemId" : "5f41af56-df4c-4837-9b3c-10781335757f",
					"quantity" : 5.0
				},
				
				{
					"itemId" : "5530e6a0-4748-4926-b134-50ca9ecb9dcf",
					"quantity" : 3.0
				}
			],
			"itemId" : "c60b9627-fc2b-4319-97c5-05921cb976c6",
			"quantity" : 1.0
		}
	]
}
```

## `sm.gameData.pipeNetworks` **[Table]**

This table is used to store all the informations about the pipe systems in each bodies, it also prevent a lot of lag issues, the pipe system is just called once per pipe systems other then once per PARTS connected to the pipe system (crafters, vacuumpipes and others) when the body is updated (it's one of the things that causes enormous lag spike on big bases).
So here is how the table looks like :
```lua
{
    {<Body>, id = 1} = {
        {
            tick = 574093, 
            shapes = { {<Shape>, id = 28}, {<Shape>, id = 17}, {<Shape>, id = 16}, {<Shape>, id = 13} }, 
            tags = {
                VacuumPipe = {{<Shape>, id = 12} = {}, {<Shape>, id = 30} = {} }, 
                Container = {{<Shape>, id = 28} = {indexes = {0}}, {<Shape>, id = 85} = {indexes = {0}}, {<Shape>, id = 95} = {indexes = {0}}, {<Shape>, id = 6} = {indexes = {0}}, {<Shape>, id = 9} = {indexes = {0}}}}, 
            containers = {{<Container>, id = 21}, {<Container>, id = 3}, {<Container>, id = 24}, {<Container>, id = 4}, {<Container>, id = 25}}, 
            interactables = {{<Interactable>, id = 19}, {<Interactable>, id = 12}, {<Interactable>, id = 11}, {<Interactable>, id = 8} }
        }
    }
}
```

## `sm.gameData.pipePath` [Table]

Table of all the path already taken by the `CompatLibs.playPipeTransferEffect()` function to prevent new pipe path calculus that take a lot of memory.
Here is how the table looks in the lua format :
```lua
{
    {<Body>, id = 1} = {
        [85006] = { -- = (startShape:getId()*1000 + endShape:getId())
            tick = 601760, 
            path = {
                {<Shape>, id = 85}, {<Shape>, id = 32}, {<Shape>, id = 31}, {<Shape>, id = 30}, {<Shape>, id = 6}}
            }
        }, 
    tool = {<Tool>, id = 6}
}
```

# Compatibility Library's Functions

## `CompatLibs.getUuidData( uuid )`

Return all the data about an object in its set

**Parameters :**
 - `uuid` **[Uuid]** or [String] : The uuid of the object

**Returns [table] :** All the data of an objects in its set + all the data about the part in `sm.localData.set`.

## `CompatLibs.getTagContent( tag )`

Return all the Uuids in a tag

**Parameters :**
 - `tag` **[String]** : Name of the checked tag

**Returns [Table] :** An array of all the uuids **[String]** in a tag with their tag data

## `CompatLibs.getUuidTagList( uuid )`

Return all the tags that contain a uuid

**Parameters :**
 - `uuid` **[Uuid]** or **[String]** : The checked uuid

**Returns [table] :** An array of all the tags **[String]** that contain the uuid with their tag data

## `CompatLibs.isUuidInTag( uuid, tag )`

Return whether a uuid is in a tag or not

**Parameters :**
 - `uuid` **[Uuid]** or **[String]** : The checked uuid
 - `tag` **[String]** : The checked tag

**Returns :** 
 - **[Bool]** : If the uuid is in the tag
 - **[Table]** : The data of the uuid in the tag

## CompatLibs.addTemporaryPart( uuid, ModID, setPath, type, tags )
> [!NOTE]
> This is used if you need to have the part in `sm.localData.set` and `sm.localData.tags` before the [ModDatabase](https://steamcommunity.com/sharedfiles/filedetails/?id=2504530003) detects you newer blocks (so before you update your mod on Steam)

**Parameters :**
 - `uuid` **[Uuid]** or **[String]** : The added uuid
 - `ModID` **[String]** : The local ID of your mod
 - `setPath` **[String]** : The path to your object path from your mod rootfolder (so path are like `/Objects/Database/shapeset.json`)
 - `type` **[String]** : The type of object your object is (so like `shape`, `tool`, `block` and so on)
 - `tags` **[Table]** : The table of your objects tags with their tag data

## `CompatLibs.setUvFrame( Shape, UvFrame, glowMultiplier )` **SERVER-SIDE**
> [!IMPORTANT]
> All the next functions should be used from a part connected to a pipe system and should be on **SERVER SIDE**

> [!NOTE]
> This function is not really reliable at the current state of the game / library (if you have any idea tell me please)

Is used to control the color and the glow of a given pipe in a pipe system.

**Parameters :**
 - `Shape` **[Shape]** : The pipe
 - `UvFrame` **[Int]** : Index of the color frame (0 : black, 1 : red, 2 : blue, 3 : green)
 - `glowMultiplier` **[Number]** : How the pipe glowy iw ( from 0.0 to 1.0)

## `CompatLibs.BuildPipeNetwork( Shape )` **SERVER-SIDE**
> [!NOTE]
> If you use a part on the pipe system you are building use `CompatLibs.PipeNetwork_onBodyChange()` to prevent lag issues

Build the pipe system around a given shape (like in `sm.gameData.pipeNetworks`)

**Parameters :**
 - `Shape` **[Shape]** : The shape we want the pipe system of.

**Returns [Table] :** The pipe network

## `CompatLibs.PipeNetwork_onBodyChange( self )` **SERVER-SIDE**
> [!NOTE]
> Use this function as showed at the start of the wiki

This function is useful to keep the pipe system updated, and prevent lag issues because it calculate the pipe system just one time per pipe system other than one time per part.
All the informations about the pipe system are automaticly stored in `self.pipeNetwork`

**Returns [Table] :** The pipe network

## `CompatLibs.getShape( ShapeArray , container )` **SERVER-SIDE**

This function return the shape linked to a container from an array of shape (including the researched one).
This could be useful in a pipe network

**Parameters :**
 - `ShapeArray` **[Table]** : Array of shapes **[Shape]** in which is the researched shape
 - `container` **[Container]** : The container we search the shape that is attached to

**Returns [Shape] :** The searched shape

## `CompatLibs.playPipeTransferEffect( self, ShapeA, ShapeB, uuid )` **SERVER-SIDE**
> [!WARNING]
> You need to call this function from a part that is connected to same pipe network as the other shapes
This function creates the effect of a part moving through a pipe like the vanilla one from point A to B.

**Parameters :**
 - `ShapeA` **[Shape]** or **[Container]** : The start point
 - `ShapeB` **[Shape]** or **[Container]** : The end point
 - `uuid` **[Uuid]** : The uuid of the parts showed in the pipe