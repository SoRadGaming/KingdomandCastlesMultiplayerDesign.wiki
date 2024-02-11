## Here, we listen to the placement of a building and send this data to a function that acts like a client. (Move building by 1 in both x and z)

```
        private static int Count = 0; // To prevent infinite loop

        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("OnPlacement")]
        public static class DataPatch2 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance, bool byAI) {
                helper.Log("================================");
                helper.Log("Building placed");
                helper.Log(__instance.UniqueName);
                helper.Log("X: " + __instance.GetCell().x + " Z: " + __instance.GetCell().z);
                helper.Log("LandmassIndx: " + __instance.GetCell().landMassIdx); 
                
                // Only for SP testing - This is to prevent the building from being placed twice and crashing the game
                if (__instance.UniqueName == "keep") return;
                
                // Prevent infinte loop
                if (Count > 0) {
                    Count--;
                    return;
                }
                Count++;
                
                // Send Data to Client
                AddBuilding(__instance);
            }
        }
```

## Here we have the function that would run the Client side
```
        public static void AddBuilding(Building host_data)
        {
            // Data used is UniqueName, guid, position, rotation - This is enough to create the building on the client (Useful to reduce data sent to client)
            
            // Create a new building
            Building building = Instantiate(GameState.inst.GetPlaceableByUniqueName(host_data.UniqueName));
            building.Init();
            
            // Force Same Guid - This is needed for the client to know what building to update
            building.guid = host_data.guid;
            
            // Ensure the building is placed in the correct location and rotation - TODO remove offset
            building.transform.position = new Vector3(host_data.GetCell().Position.x + 1, 0.0f, host_data.GetCell().Position.z + 1);
            building.transform.GetChild(0).rotation = host_data.transform.GetChild(0).rotation; // This is the original rotation
            
            // Place the building in the world - 4 Different Types to Call this function
            World.inst.Place(building);
        }
```