## Three Main Steps
Here, I have taken three main approaches to creating a game trainer; first, we need to detect when there is an update to the data we wish to use. Second, we need to be able to capture that event data. Third, we need a way to re-inject that data into a new game instance. So, how do we know what variables need to be listened to?

## Variables to Track
The simple way to figure out what to track and sync is to look at the load functions. Per our understanding, the game injects data into the map when loading a save. We can use the methods used here to sync multiplayer data. Classes that have their data saved in the save file have two main methods, `Pack()` & `UnPack()`. We can look into the data stored in the `Pack()` methods and check writes to these variables to see what data must be tracked (_Note: There are small spelling changes in code_). Once we make a list of all the writes done on all these variables, we can start creating **postfix** to call event handlers.

## How do we Sync Client Specific Data
The game utilised randomly generated Guid; these are used to index all unique attributes. Every villager and building has a unique Guid, so it is important to sync the Guid; they are commonly public and can be overridden simply. Syncing this variable means we can update a specific building on the client by passing the Guid of the building, running the `Player.inst.GetBuiulding(Guid)`, and then running the corresponding function with variables sent from the host. It works with Villagers as well!

## Order of Operation
Our event listeners are at the bottom of the call stack; they are the final write operations to the tracked variables from `Pack()`; this means any checks to see if the operation is valid have already passed, for example, if building cell is occupied, these checks have already been passed on the host, which is why we are able to inject the code at the lower level, instead of dealing with the complex call stack and multiple if statement pathways. To call the assisting functions, we can look at top-level and check all other function calls to reach the lower level; this may be necessary for things like villagers, which are added to an array in the **Player.inst** at the top level of the call stack.

