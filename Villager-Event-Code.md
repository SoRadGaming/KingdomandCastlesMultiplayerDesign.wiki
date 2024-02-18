# Here, we have the code to deal with all the events in the Villager Event List

## Code has some unnecessary steps
As I don't have access to the MP code, I made the second player simply **offset** by an **X** amount of Cell blocks.
I also have a custom function to grab the villager; because the GUID is the same, it will hold the original villager every time, hence the extra if statement, but in MP mode, this is unnecessary.
```
        public static Villager GetVillagerClone(Villager original)
        {
            for (int index = 0; index < Player.inst.Workers.Count; ++index)
            {
                if (Player.inst.Workers.data[index].guid == original.guid)
                {
                    return Player.inst.Workers.data[index];
                }
            }
            return null;
        }
```

I also have simple counters to prevent infinite looping of the event listener; this is a shortcut and not how it should be handled because when we call our clone call, it reruns the event. Hopefully, the code can tell between an MP injection and a self-completed one in its implementation. 
```
public static int Count13 = 0;
// Prevent infinite loop
if (Count13 > 0) { Count13--; return; }
Count13++;
```

## Villager Spawn
This function is a bit more complex; we must override the randomly generated values. You will also notice a lot of function calls, which are necessary for the villager to function.
```
        // Villager villager = Villager.CreateVillager();
        // Player.inst.Workers.Add(villager);
        // Player.inst.Homeless.Add(villager);
        // villager.TeleportTo(this.transform.position);
        [HarmonyPatch(typeof(VillagerSystem))]
        [HarmonyPatch("AddVillager")]
        public static class DataPatch13 {
            //A function to run after target function invocation
            private static void Postfix(Villager __result, VillagerSystem __instance, Vector3 pos) {
                // Prevent infinite loop
                if (Count13 > 0) { Count13--; return; }
                Count13++;

                // Send Data to Client
                Villager villager = Villager.CreateVillager();
                
                // Inject Data - This is needed to sync the player model
                VillagerSystem.inst.instances.data[0].headColors.data[villager.s][villager.idx] = __result.headColor;
                VillagerSystem.inst.instances.data[0].bodyColors.data[villager.s][villager.idx] = __result.bodyColor;
                
                // TODO - Sync more data
                Player.inst.Workers.Add(villager);
                Player.inst.Homeless.Add(villager);
                
                // Sync Appearance - Need to modify the VillagerSystem to allow for this
                villager.headColor = __result.headColor;
                villager.bodyColor = __result.bodyColor;
                
                // Sync to Client
                villager.Rot = __result.Rot;
                villager.Pos = __result.Pos;
                villager.guid = __result.guid; // Force Same Guid - This is needed for the client to know what building to update

                villager.health = __result.health;
                villager.diet = __result.diet;
                
                villager.timeAlive = __result.timeAlive;
                villager.life = __result.life;
                villager.name  = __result.name;
                //villager.totalTime = __result.totalTime; animation related ?
                villager.hunger = __result.hunger; 
            }
        }
```

## Spawn Location
Mainly Called only on its Villager Spawn
```
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("TeleportTo")]
        public static class DataPatch14 {
            //A function to run after target function invocation
            private static void Postfix(Villager __instance, Vector3 newPos) {
                // Prevent infinite loop
                if (Count14 > 0) { Count14--; return; }
                Count14++;
                
                // Send Data to Client
                Villager clone = GetVillagerClone(__instance);
                if (clone != null)
                {
                    clone.TeleportTo(new Vector3(newPos.x + offset, newPos.y, newPos.z));
                } else
                {
                    Count14--;
                }
            }
        }
```

## Villager Health
```
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("HealSickness")]
        public static class DataPatch15 {
            //A function to run after target function invocation
            private static void Postfix(Villager __instance) {
                // Prevent infinite loop
                if (Count15 > 0) { Count15--; return; }
                Count15++;
                
                // Send Data to Client
                Villager clone = GetVillagerClone(__instance);
                if (clone != null)
                {
                    clone.HealSickness();
                } else
                {
                    Count15--;
                }
            }
        }
        
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("BecomeSick")]
        public static class DataPatch16 {
            //A function to run after target function invocation
            private static void Postfix(Villager __instance, int infectionStrength) {
                // Prevent infinite loop
                if (Count16 > 0) { Count16--; return; }
                Count16++;
                
                // Send Data to Client
                Villager clone = GetVillagerClone(__instance);
                if (clone != null)
                {
                    clone.BecomeSick(infectionStrength);
                } else
                {
                    Count16--;
                }
            }
        }
```

## Update the villagers Mind? - Not sure what it does but its needed
```
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("UpdateMind")]
        public static class DataPatch17 {
            //A function to run after target function invocation
            private static void Postfix(Villager __instance, float dt, float twitchSpeedModDt, float rotateDistanceDt, int currFrame) {
                // Prevent infinite loop
                if (Count17 > 0) { Count17--; return; }
                Count17++;
                
                // Send Data to Client
                Villager clone = GetVillagerClone(__instance);
                if (clone != null)
                {
                    clone.UpdateMind(dt, twitchSpeedModDt, rotateDistanceDt, currFrame);
                } else
                {
                    Count17--;
                }
            }
        }
```

## Hunger/Diet
```
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("TryEat")]
        public static class DataPatch18 {
            //A function to run after target function invocation
            private static void Postfix(Villager __instance) {
                // Prevent infinite loop
                if (Count18 > 0) { Count18--; return; }
                Count18++;
                
                // Send Data to Client
                Villager clone = GetVillagerClone(__instance);
                if (clone != null)
                {
                    clone.TryEat();
                } else
                {
                    Count18--;
                }
            }
        }
```

## Work Location
```
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("SetWorkPosition")]
        public static class DataPatch19 {
            //A function to run after target function invocation
            private static void Postfix(Villager __instance, Vector3 newWorkPosition) {
                // Prevent infinite loop
                if (Count19 > 0) { Count19--; return; }
                Count19++;
                
                // Send Data to Client
                Villager clone = GetVillagerClone(__instance);
                if (clone != null)
                {
                    clone.SetWorkPosition(new Vector3(newWorkPosition.x + offset, newWorkPosition.y, newWorkPosition.z));
                } else
                {
                    Count19--;
                }
            }
        }
```

## TODO
* Update Pathing - Breaks SP

# Resrouce Management - Out of Scope
* DestroyHeldResources
* DropResources
* PickupResource
* DestroyResources