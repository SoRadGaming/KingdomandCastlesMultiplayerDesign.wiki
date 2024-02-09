Here is a List of Variables that are saved per Building

```
    public Guid guid;
    public string uniqueName;
    public SerializableVector3 globalPosition;
    public SerializableVector3 localPosition;
    public SerializableQuaternion rotation;
    public ResourceAmount CollectForBuild;
    public bool built;
    public bool placed;
    public bool open;
    public bool doBuildAnimation = true;
    public bool constructionPaused;
    public float constructionProgress;
    public float life;
    public float ModifiedMaxLife;
    public int yearBuilt = -1;
    public float decayProtection;
    [OptionalField(VersionAdded = 3)]
    public bool seenByPlayer;
    public List<object> components = new List<object>();
    public List<object> jobs = new List<object>();
    [OptionalField(VersionAdded = 2)]
    public string customName;
```

We need to listen to all these variables and create an event when any of the above changes.
We Could pass the entire rebuilding data on any change, as it's more straightforward to inject but super high traffic flow.

# public void CompleteBuild() -> this.built = true;
# public void OnPlacement(bool byAI) -> this.placed = true;
# public void Init() -> this.open = true; || public bool Open -> this.open = value;


