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

We need to listen to some of these variables and create an event when any of the above changes.
We Could pass the entire rebuilding data on any change, as it's more straightforward to inject but super high traffic flow.

List of Data that Needs Event Listeners
```
    public ResourceAmount CollectForBuild; // Resources for the building, potentially out of scope
    public bool built; //Done - Need to Test
    public bool placed; //Done - Need to Test
    public bool open; //Done - Need to Test
    public bool constructionPaused; //Done - Need to Test
    public float constructionProgress; //Done - Need to Test
    public float life; //Done - Need to Test
    public float decayProtection; //Done - Need to Test
    [OptionalField(VersionAdded = 3)]
    public bool seenByPlayer; //Done - Need to Test
    public List<object> components = new List<object>(); // Seems to be related to saving data???
    public List<object> jobs = new List<object>(); // A lot of Modified Calls
    [OptionalField(VersionAdded = 2)]
    public string customName; // Seems to be set on Placement, but I forget if you can rename in this game
```
### CollectForBuild

### public void CompleteBuild() -> this.built = true;

### public void OnPlacement(bool byAI) -> this.placed = true;

### public bool Open -> this.open = value;

### public void EnterPausedConstruction() -> this.constructionPaused = true; || public void ExitPausedConstruction() -> this.constructionPaused = false;

### private void UpdateConstruction(float dt) -> this.constructionProgress = this.resourceProgress;

### private void RepairInternal(float amount) -> this.Life = Mathf.Clamp(this.Life, 0.0f, this.ModifiedMaxLife);

### public bool TryApplyDecay() -> this.decayProtection -= this.decayRate;

### public void SetVisibleForFog(bool val) -> this.seenByPlayer = true;
