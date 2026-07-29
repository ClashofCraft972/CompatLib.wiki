The Compatibility Library mod is a library that aims to allow interconnectivity between mods by creating a common environnement where mods can share informations. It adds a brand new tag system like Minecraft, you can suggest and check the existing tags name in this [google folder](https://drive.google.com/drive/folders/1ZujH5DYTK7tPxhyR9ZLuF5tNTtis5KX2?usp=sharing).

In this page, you'll find all the info to use the Comptability Library mod.

> [!IMPORTANT]
> **For now, this mod is NOT updated for 1.0 due to problems created by Axolot and issues with the ModDatabase (a dependancy)**
> In case of any problem, suggestion, message me (@\_1g\_\_) on Discord or open an [issue](https://github.com/ClashofCraft972/CompatLibs/issues).

# How to configure your mod to enable the Compatibility Library 

## Add the Compatibilty library to your mod dependancy

This will install automaticly the library to the player game when they use your mod.

Write this in your dependencies in `description.json` : 
```json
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


## Create your tag file

This will be the file in which you register the objects' tags

In your mods, Create the `Compatlib` repository, create a `tags.json`, for the syntax, it must look like this :
```json
{
    "Crafter" :{
        "2af00456-b22e-4743-b338-a91934aba7c5": {"recipe" : "cookbot"},
        "b63c6440-dfc2-4da7-acdb-3c385080b2e4": {"recipe" : "craftbot"},
        "b7571f6f-9d53-44ba-99d2-3b4f05e6fd0f": {"recipe" : "craftbot"},
        "5cb15c93-4fa9-48da-9974-2e95ca6c9e1c": {"recipe" : "refinery"},
        "767a3121-2c31-473c-a5ab-27e188fdd55a": {"recipe" : "dressbot"}
    },
    "AggroUnit" : {
        "04761b4a-a83e-4736-b565-120bc776edb2": {},
        "c3d31c47-0c9b-4b07-9bd4-8f022dc4333e": {},
        "9dbbd2fb-7726-4e8f-8eb4-0dab228a561d": {},
        "fcb2e8ce-ca94-45e4-a54b-b5acc156170b": {},
        "9f4fde94-312f-4417-b13b-84029c5d6b52": {}
    }
}
```

## Create Custom recipes 

This use the same system as QM's Modded Craftbot Recipes gamemode ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2816900681), [Github](https://github.com/QuestionableM/Modded-Craftbot-Recipes/blob/main/README.md))

## For custom connection type and others _(the list my be longer soon)_

In your mods, Create the `Compatlib` repository, create a `misc.json`, for the syntax, it must look like this :
```json
{
    "connectionTypes":{
        "gasoline" : { "consume" : "d4d68946-aa03-4b8f-b1af-96b81ad4e305"},
        "electricity" : { "consume" : "910a7f2c-52b0-46eb-8873-ad13255539af"},
        "ammo" : { "consume" : "bfcfac34-db0f-42d6-bd0c-74a7a5c95e82"},
        "water" : { "consume" : "869d4736-289a-4952-96cd-8a40117a2d28"}
        }
}
```

# Compatibility library mod's Variables

> [!WARNING]
> The creative related content is stored with a nil uuid (`"00000000-0000-0000-0000-000000000000"`)
> The survival related content is stored with this uuid (`"00000000-0000-0000-0000-000000000001"`)
> The challenge related content is stored with this uuid (`"00000000-0000-0000-0000-000000000002"`)

> [!NOTE]
> All the collected data is from the ModDatabase ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2504530003), [Github](https://github.com/TechnologicNick/scrap-mechanic-mod-scraper))


## `sm.localData.ModsIds` **[Table]**

An array of the loaded mods `localId` **[String]**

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

## sm.interactable.connectionData

A table with all the attributes given by the `misc.json` data under the `connectionTypes` key


# Compatibility Library's Functions

## `CompatLibs.getUuidData( uuid )`

Returns all the data about an object in its set

**Parameters :**
 - `uuid` **[Uuid]** or **[String]** : The uuid of the object

**Returns [table] :** All the data of an objects in its set + all the data about the part in `sm.localData.set`.

## `CompatLibs.getTagContent( tag )`

Returns all the Uuids in a tag

**Parameters :**
 - `tag` **[String]** : Name of the checked tag

**Returns [Table] :** An array of all the uuids **[String]** in a tag with their tag data

## `CompatLibs.getUuidTagList( uuid )`

Returns all the tags that contain a uuid

**Parameters :**
 - `uuid` **[Uuid]** or **[String]** : The checked uuid

**Returns [table] :** An array of all the tags **[String]** that contain the uuid with their tag data

## `CompatLibs.isUuidInTag( uuid, tag )`

Returns whether a uuid is in a tag or not

**Parameters :**
 - `uuid` **[Uuid]** or **[String]** : The checked uuid
 - `tag` **[String]** : The checked tag

**Returns :** 
 - **[Bool]** : If the uuid is in the tag
 - **[Table]** : The data of the uuid in the tag

## CompatLibs.addTemporaryPart( uuid, ModID, setPath, type, tags )
> [!NOTE]
> This is used if you need to have the part in `sm.localData.set` and `sm.localData.tags` before the [ModDatabase](https://steamcommunity.com/sharedfiles/filedetails/?id=2504530003) detects you newer objects (so before you update your mod on Steam)
