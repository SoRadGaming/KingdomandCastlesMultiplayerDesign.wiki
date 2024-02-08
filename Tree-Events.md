Here We Have Two Main Events with Trees, When a Tree is Removed or When a Tree Grows.

Both events can effectively be captured.

### Adding Trees Event
This code runs anytime a tree is added to the map. It contains minimal data that is needed, and potentially, only the syncing of one cell is necessary, with clients overriding their data with the data sent by the host.
```
        [HarmonyPatch(typeof(Cell))]
        [HarmonyPatch("AddTreeId")]
        public static class DataPatch2 {
            //A function to run after target function invocation
            private static void Postfix(Cell __instance, int idx) {
                helper.Log("================================");
                helper.Log("Tree Added!");
                helper.Log("X: " + __instance.x + " Z: " + __instance.z);
                helper.Log("Tree Amount on Cell is " + __instance.TreeAmount);
                helper.Log("================================");
            }
        }
```

### Removing Tree Event
This runs as soon as any tree is removed from a cell; remember, a cell can have multiple trees; it runs once for each tree in the removed cell. Including the last where the **__instance.TreeAmount == 0**.
```
        [HarmonyPatch(typeof(Cell))]
        [HarmonyPatch("RemoveTreeId")]
        public static class DataPatch3 {
            //A function to run after target function invocation
            private static void Postfix(Cell __instance, int idx) {
                helper.Log("================================");
                helper.Log("Tree Removed!");
                helper.Log("X: " + __instance.x + " Z: " + __instance.z);
                helper.Log("Tree Amount on Cell is " + __instance.TreeAmount);
                helper.Log("================================");
            }
        }
```

Note:
This will not play animations to whoever receives this data; it will bypass all that code, including the **BaseCutterJob.DoHarvest** Means no resources will be synced. But I plan on finding a way to do this universally.