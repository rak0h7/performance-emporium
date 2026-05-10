# Slime Pop Kingdom — Complete Setup Guide

## Overview
A candy-themed RNG slime collector tycoon.  
Players roll eggs, collect slimes of 5 rarities, place them in a kingdom plot,
merge 3 identical slimes to upgrade, and idle-earn Candy from placed slimes
and upgradable candy machines.

---

## Step 1 — Studio settings
1. Open **Game Settings → Security**
2. Enable **"Allow HTTP Requests"**
3. Enable **"Enable Studio Access to API Services"** (DataStore works in Studio)

---

## Step 2 — Folder structure
Create these exact folders and scripts in the Explorer:

```
ServerScriptService/
  SlimePop/                     ← Folder
    GameManager.server.lua      ← Script
    DataManager.server.lua      ← Script
    SlimeManager.server.lua     ← Script
    CandyDropper.server.lua     ← Script
    MachineManager.server.lua   ← Script

ReplicatedStorage/
  Config/                       ← Folder
    SlimeConfig.lua             ← ModuleScript
  Events/                       ← Folder  (RemoteEvents below)
  SlimeModels/                  ← Folder  (optional model assets)
  Sounds/                       ← Folder  (sound assets)

StarterGui/
  MainHUD/                      ← ScreenGui
    HUDController.client.lua    ← LocalScript
    (GUI elements below)
  Inventory/                    ← ScreenGui
    InventoryController.client.lua ← LocalScript
    (GUI elements below)
  MergeUI/                      ← ScreenGui
    (GUI elements below)

StarterPlayerScripts/
  MergeController.client.lua    ← LocalScript

Workspace/
  Plots/                        ← Folder
    (Plot parts below)
```

---

## Step 3 — RemoteEvents
Inside **ReplicatedStorage/Events**, create these RemoteEvent objects.
Names are **case-sensitive**.

| Name            | Direction          |
|-----------------|--------------------|
| RollEgg         | Client → Server    |
| EggResult       | Server → Client    |
| PlaceSlime      | Client → Server    |
| MergeSlimes     | Client → Server    |
| MergeResult     | Server → Client    |
| UpdateInventory | Server → Client    |
| BuyUpgrade      | Client → Server    |
| CandySync       | Server → Client    |

---

## Step 4 — Sounds
Inside **ReplicatedStorage/Sounds**, insert Sound objects with these names:

| Name         | Suggested SoundId (free Roblox assets)        |
|--------------|-----------------------------------------------|
| RollSound    | rbxassetid://4612332153  (pop / bubble)       |
| RareSound    | rbxassetid://4612332153  (sparkle / chime)    |
| MergeSound   | rbxassetid://4612332153  (whoosh + ding)      |
| CandyCollect | rbxassetid://4612332153  (coin collect)       |

Replace SoundId values with any royalty-free audio assets from the Toolbox.

---

## Step 5 — Kingdom Plots
In **Workspace/Plots**, create one Part per potential player:

- Name each Part **"Plot_N"** (N = 1, 2, 3...) initially
- When a player joins, SlimeManager assigns them a plot by setting its
  `OwnerId` attribute to the player's UserId and renaming it.
- Size: 50 × 1 × 50 is a good starting kingdom size.
- Make it Anchored, non-collidable top surface recommended.
- Add a **PointLight** named "CandyMachine" inside the plot for the machine
  glow effect used by MachineManager.

---

## Step 6 — MainHUD ScreenGui
Inside **StarterGui/MainHUD**, create:

```
ScreenGui
  MainHUD (Frame — full screen anchor)
    CandyLabel       TextLabel  — top left, shows 🍬 count
    GemLabel         TextLabel  — next to CandyLabel, shows 💎 count
    RollButton       TextButton — large center button "🥚 ROLL!"
    RollCostLabel    TextLabel  — below RollButton, "Cost: 50 🍬"
    LuckBoostToggle  TextButton — "Luck Boost OFF"
    MergeToggle      TextButton — "⚗️ Merge"
    ResultFrame      Frame      — center screen, hidden by default
      ResultLabel    TextLabel  — "Common Slime!" etc.
```

---

## Step 7 — Inventory ScreenGui
Inside **StarterGui/Inventory**, create:

```
ScreenGui
  ToggleButton   TextButton     — "🐾 My Slimes" (corner of screen)
  InventoryFrame Frame
    SlimeGrid    ScrollingFrame — grid layout
      SlimeTemplate Frame (Visible = false — used as template)
        TierLabel  TextLabel
        MultLabel  TextLabel
        PlaceButton TextButton
```

Add a **UIGridLayout** inside SlimeGrid:
- CellSize: `{0, 88}, {0, 88}`
- CellPadding: `{0, 8}, {0, 8}`

---

## Step 8 — MergeUI ScreenGui
Inside **StarterGui/MergeUI**, create:

```
ScreenGui
  MergeFrame  Frame
    Slot1       Frame — merge slot 1
      SlotLabel TextLabel
    Slot2       Frame
      SlotLabel TextLabel
    Slot3       Frame
      SlotLabel TextLabel
    MergeButton TextButton — "⚗️ Merge!"
    ClearButton TextButton — "Clear"
    MergeLabel  TextLabel  — status text
```

---

## Step 9 — Slime Models (optional but recommended)
For each tier, create a Model in **ReplicatedStorage/SlimeModels** named:
- `CommonSlime`
- `UncommonSlime`
- `RareSlime`
- `EpicSlime`
- `LegendarySlime`

Each model needs:
- A **Part** named `HumanoidRootPart` (the body) — set as PrimaryPart
- A **Humanoid** inside it
- Any decorative parts, accessories, decals you like!

If a model isn't found, SlimeManager auto-generates a coloured sphere.

---

## Step 10 — Connecting inventory cards to the merge system
In **InventoryController.client.lua**, add a "Merge" button to the
`SlimeTemplate` card (alongside PlaceButton), and wire its click to:

```lua
_G.AddToMerge({
    Tier   = slimeData.Tier,
    Shiny  = slimeData.Shiny,
    SlotId = slimeData.SlotId,
})
```

This calls the function exported by `MergeController.client.lua`.

---

## Step 11 — Upgrade button
Add an **UpgradeButton** TextButton somewhere in MainHUD.
Wire its click:

```lua
local BuyUpgrade = Events:WaitForChild("BuyUpgrade")
upgradeButton.MouseButton1Click:Connect(function()
    BuyUpgrade:FireServer()
end)
```

Costs (from SlimeConfig.UpgradeCosts): 100 → 300 → 750 → 2000 → 5000 Candy.
Multipliers: ×1 → ×2 → ×4 → ×8 → ×20.

---

## Customisation tips

- **Change slime odds**: edit `RollWeight` values in `SlimeConfig.lua`
- **Add new tier**: append to `Config.Tiers` array (keep it sorted weakest→strongest)
- **Change roll cost**: `Config.RollCost`
- **Autosave interval**: `Config.AutosaveDelay` (seconds)
- **Lucky streak threshold**: `Config.LuckyStreakThresh`

---

## Architecture diagram

```
PlayerAdded
   │
   ├─► GameManager  → creates leaderstats
   ├─► DataManager  → loads DataStore → populates leaderstats + OwnedSlimes
   └─► SlimeManager → waits for RollEgg / PlaceSlime / MergeSlimes events

Every second:
   CandyDropper → scans workspace for owned slimes → credits Candy

Every 60 s:
   DataManager → autosaves all players

Client:
   HUDController      ← CandySync, EggResult
   InventoryController ← UpdateInventory
   MergeController    ← MergeResult
```

---

## Common issues

| Symptom | Fix |
|---|---|
| DataStore errors in Studio | Enable "Enable Studio Access to API Services" |
| Slimes spawn at wrong position | Check Plot parts are Anchored and the Plots folder is in Workspace |
| Roll button does nothing | Check RemoteEvent names are exact — case-sensitive |
| Inventory doesn't update | Verify UpdateInventory RemoteEvent fires from SlimeManager |
| Merge fails silently | Check OwnedSlimes folder exists on player; print MergeResult errMsg |
