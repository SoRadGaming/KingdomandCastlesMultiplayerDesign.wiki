Is Run on any Tree Remove Event, When Tree Falls animation PLays if the tree is removed for any reason—cell check if 0, then cell free.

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

```
2024-02-08T23:50:23:================================
2024-02-08T23:50:23:Tree Removed!
2024-02-08T23:50:23:X: 74 Z: 91
2024-02-08T23:50:23:Tree Amount on Cell is 1
2024-02-08T23:50:23:================================
2024-02-08T23:50:23:================================
2024-02-08T23:50:23:Tree Removed!
2024-02-08T23:50:23:X: 74 Z: 91
2024-02-08T23:50:23:Tree Amount on Cell is 0
2024-02-08T23:50:23:================================
```