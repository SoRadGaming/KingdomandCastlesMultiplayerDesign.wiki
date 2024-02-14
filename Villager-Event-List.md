Manages all Villagers public static Villager CreateVillager() => VillagerSystem.inst.AddVillager(Vector3.zero);

```
      this.hunger = v.hunger;
      this.guid = v.guid;
      this.pos = (SerializableVector3) v.Pos;
      this.workPos = (SerializableVector3) v.workPosition;
      this.sick = v.sick;
      this.sickTime = v.sickTime;
      this.sicknessStrength = v.sicknessStrength;


      this.skillsArray = new Skill[v.skills.Count]; // TODO
      for (int index = 0; index < v.skills.Count; ++index)
        this.skillsArray[index] = v.skills.data[index];


      this.name = v.name;
      this.carryCount = v.HeldResources.Count;
      if (this.carryCount > 0)
        this.carryType = v.HeldResources[0].type;

      this.life = v.life; // TODO

      this.timeAlive = v.timeAlive;
      this.health = v.health;
      this.diet = v.diet;
```

ON INIT() - Sync on Creation
this.hunger = SRand.Range(0.0f, Player.inst.SecondsPerEat);
this.guid = unique id generated
this.name = NameList.GetRandomName();

this.pos -> public void TeleportTo(Vector3 newPos) || private void WalkPath(float dt, float twitchSpeedModDt, float rotateDistanceDt)

public void SetWorkPosition(Vector3 newWorkPosition) => this.workPosition = newWorkPosition;

this.sick => public void HealSickness() || public void BecomeSick(int infectionStrength)

this.carryCount => this.HeldResources => public void DestroyResources() || public void PickupResource(FreeResource resource, Vector3 carryPos, bool playSfx = true) || public void DestroyHeldResources() || public void DropResources()

this.timeAlive = num * (float) SRand.Range(15, 30); => public void UpdateMind(float dt, float twitchSpeedModDt, float rotateDistanceDt, int currFrame)

this.health => public bool TryEat() || this.InitDiet(); => Init()

this.diet => public bool TryEat() - read only?