#Purpose
This feature does exactly what the name implies. It allows you to run more than the default 3 worlds on your server. It also is equipped with a basic suite of commands for configuring and managing worlds with ease.

----

#Configuration
As most of the functionality of this plugin is provided by commands there are only a few configuration options.

Here is an example config file:
````YAML
autoLoadWorlds: false
enableSafeSpawnMode: true
confirmTimeout: 5000
worlds:
- world
- world_nether
- world_the_end
````

##autoLoadWorlds
When ````true```` the plugin will attempt to load every world it finds in the world-container

##enableSafeSpawnMode
This enables a feature called Safe Spawn. When activated Safe Spawn will check the spawn point of every world and ensure that it is safe. See Safe Spawn.

##confirmTimeout
When a dangerous operation is run, only worlddelete at the moment, a confirmation must be given to allow the operation to proceed. This is the timeout period for that confirmation in milliseconds. So the default value of ````5000```` would mean 5 seconds.

##worlds
This is a string list of worlds that will always be loaded regardless of the value of ````autoLoadWorlds````. Note that the worlds listed here will only be loaded if they exist. This cannot be used to auto create worlds

----

#Commands
##worldcreate  
`/worldcreate <World Name> [Seed] [Generator Type] [Environment] [Generate Structures]`  
`/worldcreate <World Name> [Seed] [Generator Type] [Environment]`  
`/worldcreate <World Name> [Seed] [Generator Type]`  
`/worldcreate <World Name> [Seed]`  
`/worldcreate <World Name>`  

###Example
`/worldcreate funland anAwesomeSeed NORMAL AMPLIFIED`

###Permission
`spigotplus.multiworld.command.create`

###Usage
This command is used to create new worlds. It requires only one argument, the name that will be given to the new world. The second argument must be the seed to use when generating the world. The generator type instructs the server to generate an overworld, nether, or end world. Use the environment parameter to create an amplified or flat world. Generate structures controls whether things like villages or strongholds will be generated

---

##worlddelete
`/worlddelete <World Name>`

###Example
`/worlddelete funland`

###Permission
`spigotplus.multiworld.command.delete`

###Usage
Use this command to delete a world. Before you can delete a world it must be unloaded

---
 
##worldload
`/worldload <World Name>`

###Example
`/worldload funland`

###Permission
`spigotplus.multiworld.command.load`

###Usage
This command is used to manually load a world

---

##worldunload
`/worldunload <World Name>`

###Example
`/worldunload funland` 

###Permission
`spigotplus.multiworld.command.unload`

###Usage
The usage of this command is fairly simple, just give the name of the world to be unloaded as a parameter. However, there must be no players in that world.

---
			
##worldgamerule & worldproperty
`/worldgamerule [World Name] <Gamerule> (New Value)`  
`/worldgamerule [World Name] <Gamerule>`  
`/worldgamerule <Gamerule> (New Value)`  
`/worldgamerule <Gamerule>`  

###Example
`/worldproperty funland AllowPVP`

###Permission
`spigotplus.multiworld.command.gamerule`  
`spigotplus.multiworld.command.property`  

###Usage
The `worldproperty` and `worldgamerule` commands are nearly identical. The main difference is the list of valid values that the commands support. These commands are used to get and set the values of gamerules and world settings.  
To get the value of a gamerule or world setting for a given world you would put the name of that setting as either the first or second parameter. It would be the second parameter if you are working from the console or you want to work with a world other than your current one. In that case you would put the world name first, followed by the setting. To set a property simply put the new value for that property as the last parameter in the command sequence

---

##worldinfo
`/worldinfo [World Name]`  
`/worldinfo`

###Example
`/worldinfo funland`

###Permission
`spigotplus.multiworld.command.info`

###Usage
This command will print all the relevant information for the given world. Warning, This command will give the seed for the world.

---

##worldgoto
`/worldgoto <World Name> [Player]`  
`/worldgoto <World Name>`  

###Example
`/worldgoto funland notYourName`

###Permission
`spigotplus.multiworld.command.goto`

###Usage
The worldgoto command is used to travel between worlds in the absence of a proper teleportation plugin. It can be used to teleport yourself or another player

---

##worldconfirm
`/worldconfirm`

###Example
`/worldconfirm`

###Permission
`spigotplus.multiworld.command.confirm`

###Usage
Used to confirm a world delete operation

---
		
##worldlist
`/worldlist`

###Example
`/worldlist`

###Permission
`spigotplus.multiworld.command.list`

###Usage
The usage of this command is trivial. Use it to list all the currently loaded worlds

---

#Permissions
`spigotplus.multiworld.command.load.[World]`  - Permission to load a certain world  
`spigotplus.multiworld.command.unload.[World]` - Permission to unload a certain world  
`spigotplus.multiworld.command.gamerule.get.[World]` - Permission to get gamerules of a world  
`spigotplus.multiworld.command.gamerule.set.[World]` - Permission to set gamerules for a given world  
`spigotplus.multiworld.command.property.get.[World]` - Same as the gamerule get permission  
`spigotplus.multiworld.command.property.set.[World]` - Same as the gamerule set permission  
`spigotplus.multiworld.command.info.[World]` - Permission to get info for a given world  
`spigotplus.multiworld.command.goto.others` - Permission to use the worldgoto command for the teleportation of other players  
`spigotplus.multiworld.command.goto.self` - Permission to teleport yourself  
`spigotplus.multiworld.enter.[World Name]` - Permission to enter the given world  
`spigotplus.multiworld.leave.[World Name]` - Permission to leave the given world

---

#Safe Spawn
This feature checks the spawn point of every world when it is loaded. The spawn point is checked to see if there is a solid block to stand on with two air spaces directly above. It will check every block within the spawn radius for these criteria. Once Safe Spawn has found a valid spawn point it will make that the spawn location for the world. Should Safe Spawn fail to find a valid spawn point it will create a valid spawn location at the original spawn point for the world