---
sidebar_position: 2
---

# Jobs

## How Jobs Work

Jobs are a core part of the server. Some jobs are simple (like Trash Cleaner), while others (like Arms Dealer and Drug Dealer) require you to gather materials or ingredients from special points around the map.

---

## Job Locations

- Use `/jobspots` to open a menu of all job locations.
- Select a job to set a waypoint to its spot.
- Go to the spot and interact to join the job.

---

## Materials & Drug Points

Some jobs require you to gather or deliver materials or drugs at special map points. These are called **Points** and are marked with map icons.

- Use `/points` to see a list of all points and their status.
- Use `/pickupspots [number]` to set a waypoint to a specific point.

### Types of Points

- **Materials Points (A, B, C):** Used for Arms Dealer job.
- **Drug Points (Pot, Coke, Meth):** Used for Drug Dealer job.
- **Each point can be a pickup (get) or delivery (deliver) spot.**

---

## Arms Dealer Job

**Goal:** Craft and sell weapons using materials.

### Step 1: Gather Materials

- Materials come in three types: **A**, **B**, and **C**.
- Go to a materials pickup point (see `/points`).
- Use `/mats get [amount]` to buy material packs (must be Arms Dealer or Crafter).
- You need money for each pack. Faction discounts may apply.
- Packs go into your inventory (max 8 at a time).

### Step 2: Deliver Packs

- At a delivery point, use `/mats deliver` to convert packs into raw materials. These will then be converted to A, B, or C materials depending on the material pack you delivered.

### Step 3: Craft Weapons

- Use `/makegun [gunname]` to craft a weapon (must be Arms Dealer, level 2+).
- You need enough raw materials (A, B, C) for the weapon.
- Use `/makegun` with no arguments to see a list of craftable weapons and their requirements.

### Step 4: Sell Weapons

- Use `/sellgun [player] [gunname] [price]` to offer a weapon to another player.
- The buyer must accept the deal.

---

## Drug Dealer Job

**Goal:** Buy, process, and sell drugs.

### Step 1: Buy Drug Materials

- Go to a drug pickup point (Pot, Coke, Meth).
- Use `/drugs get [amount]` to buy drug materials (must be Drug Dealer).
- You need money for each unit. Faction discounts may apply.
- Max amount depends on your job skill.

### Step 2: Process Drugs

- Go to a drug delivery point.
- Use `/drugs deliver [amount]` to process your materials into sellable drugs.

### Step 3: Sell Drugs

- Use `/selldrugs [player] [drug] [amount] [price]` to offer drugs to another player.
- The buyer must accept the deal.

---

## Trash Cleaner Job

- Go to the Trash Cleaner job spot.
- Enter a Trashmaster truck.
- Use `/startclean` to pick a route.
- Follow checkpoints to collect trash.
- Complete the route for a payday bonus.

---

## Smuggler Job

- Go to the Smuggler job spot.
- Enter a vehicle.
- Use `/startsmuggle` to begin.
- Follow checkpoints to pick up and deliver goods.
- Each delivery gives a random route and cash reward.

---

## Mechanic Job

- Go to the Mechanic job spot.
- Use `/repair [player] [price]` to offer repairs to nearby players.
- The other player must accept the offer.

---

## Mercenary Job

- Go to the Mercenary job spot.
- Use `/find [player]` to set a checkpoint to another player.
- Use `/tie [player]` or `/untie [player]` to restrain or release players in vehicles.

---

## Useful Commands

| Command                                 | Description                                 |
|------------------------------------------|---------------------------------------------|
| `/jobspots`                             | Show all job locations                      |
| `/points`                               | List all material/drug points               |
| `/pickupspots [number]`                  | Set waypoint to a point                     |
| `/mats get [amount]`                     | Buy material packs (Arms Dealer/Crafter)    |
| `/mats deliver`                          | Convert packs to raw materials              |
| `/drugs get [amount]`                    | Buy drug materials (Drug Dealer)            |
| `/drugs deliver [amount]`                | Process drug materials                      |
| `/makegun [gunname]`                     | Craft a weapon (Arms Dealer)                |
| `/sellgun [player] [gunname] [price]`    | Offer a weapon to a player                  |
| `/selldrugs [player] [drug] [amt] [price]` | Offer drugs to a player                   |
| `/startclean`                            | Start Trash Cleaner route                   |
| `/startsmuggle`                          | Start Smuggler route                        |
| `/repair [player] [price]`               | Offer vehicle repair (Mechanic)             |
| `/find [player]`                         | Track a player (Mercenary)                  |
| `/tie [player]` / `/untie [player]`      | Restrain/release player (Mercenary)         |
| `/skills`                                | View your job skills                        |

---

## Tips

- **Faction Ownership:** Factions can own points for bonuses and income.
- **Cooldowns:** Some commands have cooldowns—wait before using them again.
- **Progression:** Level up your job skills by working and selling.
- **Payday:** Every hour, you get paid for your job and completed tasks.

---

**Explore, experiment, and have fun! For more help, use `/help` or ask in the newbie chat.**
