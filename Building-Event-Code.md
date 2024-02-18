# Here, we have the code to deal with all the events in the Building Event List

## First, My code has some unnecessary steps
As I don't have access to the MP code, I made the second player simply **offset** by an **X** amount of Cell blocks.
I also have a custom function to grab the building; because the GUID is the same, it will hold the original building every time, hence the extra if statement, but in MP mode, this is unnecessary.
```
        public static Building GetBuildingClone(Building original)
        {
            for (int index = 0; index < Player.inst.Buildings.Count; ++index)
            {
                if (Player.inst.Buildings.data[index].guid == original.guid && 
                    Player.inst.Buildings.data[index].GetCell().Position.x == (original.GetCell().Position.x + offset))
                {
                    return Player.inst.Buildings.data[index];
                }
            }
            return null;
        }
```

I also have simple counters to prevent infinite looping of the event listener; this is a shortcut and not how it should be handled because when we call our clone call, it reruns the event. Hopefully, in its implementation, the code can tell between an MP injection and a self-completed one. 
```
public static int Count2 = 0;
// Prevent infinite loop
if (Count2 > 0) { Count2--; return; }
Count2++;
```


## Placement of Building
This is called on all building placements; this event listener runs last in the call stack and can't be cancelled.
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("OnPlacement")]
        public static class DataPatch2 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance, bool byAI) {
                // Only for SP testing - This is to prevent the building from being placed twice and crashing the game
                if (__instance.UniqueName == "keep") return;
                
                // Prevent infinite loop
                if (Count2 > 0) { Count2--; return; }
                Count2++;
                
                // Send Data to Client
                AddBuilding(__instance);
            }
        }
```

This runs on AI, or Player, or on Load. Now, the **AddBuilding **logic. _Note: Data Sent to the Client can be reduced and refactored latter_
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
            building.transform.position = new Vector3(host_data.GetCell().Position.x + offset, 0.0f, host_data.GetCell().Position.z);
            building.transform.GetChild(0).rotation = host_data.transform.GetChild(0).rotation; // This is the original rotation
            
            // Place the building in the world - 4 Different Types to Call this function
            World.inst.PlaceByAI(building);
            
            // In order to add to list, we need to call this function
            //Player.inst.AddBuilding(building);
        }
```

## Construction Progress
This might be an issue; this thing updates on every game tick (_even on 0 change_), but at least it won't run once the buildings are built.
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("UpdateConstruction")]
        public static class DataPatch7 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance, float dt) {
                if (__instance.UniqueName == "keep") return;
                
                if (Count7 > 0) { Count7--; return; }
                Count7++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    clone.constructionProgress = __instance.constructionProgress;
                } else
                {
                    Count7--;
                }
            }
        }
```

## Construction Resources
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("AddBuildResource")]
        public static class DataPatch4 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance, ResourceAmount amount) {
                // Prevent infinite loop
                if (Count4 > 0) { Count4--; return; }
                Count4++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    clone.AddBuildResource(amount);
                } else
                {
                    Count4--;
                }
            }
        }
```

## Construction Pause & Resume State
The Start of Pause:
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("EnterPausedConstruction")]
        public static class DataPatch6 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance) {
                
                // Prevent infinite loop
                if (Count6 > 0) { Count6--; return; }
                Count6++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    clone.EnterPausedConstruction();
                } else
                {
                    Count6--;
                }
            }
        }
```

Now, the Exit Pause State:
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("ExitPausedConstruction")]
        public static class DataPatch5 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance) {
                
                // Prevent infinite loop
                if (Count5 > 0) { Count5--; return; }
                Count5++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    clone.ExitPausedConstruction();
                } else
                {
                    Count5--;
                }
            }
        }
```

## Construction Complete
This is no longer needed, as the Update of Construction will call this automatically with the updates it receives from the host, and the client will tick the building and sync with the host.

## Demolish Building
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("OnDisable")]
        public static class DataPatch3 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance) {
                // Prevent infinite loop
                if (Count3 > 0) { Count3--; return;}
                Count3++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    World.inst.DemolishBuildingByPlayer(clone, false);
                } else
                {
                    Count3--;
                }
            }
        }
```

## Building Repair/Damage
```
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("Repair")]
        public static class DataPatch9 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance, float amount) {
                // Prevent infinite loop
                if (Count9 > 0) { Count9--; return; }
                Count9++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    clone.Repair(amount);
                } else
                {
                    Count9--;
                }
            }
        }
        
        //TakeDamage(float dmg, Vector3 pos, string attackerName)
        [HarmonyPatch(typeof(Building))]
        [HarmonyPatch("TakeDamage")]
        public static class DataPatch10 {
            //A function to run after target function invocation
            private static void Postfix(Building __instance, float dmg, Vector3 pos, string attackerName) {
                // Prevent infinite loop
                if (Count10 > 0) { Count10--; return; }
                Count10++;
                
                // Send Data to Client
                Building clone = GetBuildingClone(__instance);
                if (clone != null)
                {
                    clone.TakeDamage(dmg, pos, attackerName);
                } else
                {
                    Count10--;
                }
            }
        }
```

## What is left?
* Workers for Building - **Out of Scope**
* Resources Stored in Building - **Out of Scope**
Building Open/Close Status - _Low Priority_
Buildings Unique Custom Name - _Low Priority_
Particle Effects Sync - _Low Priority_