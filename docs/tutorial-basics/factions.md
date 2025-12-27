---
sidebar_position: 3
---

# Factions Guide

Factions are organized groups of players with shared goals, resources, and special features. They can be criminal, legal, or government organizations. This guide covers everything you need to know about joining, creating, and managing factions.

---

## What Are Factions?

- **Factions** are player-run organizations (gangs, companies, law enforcement, etc.).
- Each faction has its own ranks, permissions, HQ, vehicles, safe, and color.
- Some server jobs and features are only available to faction members.

---

## Joining a Faction

- **Invitation:**  
  You must be invited by a faction member with permission.  
  - The inviter uses `/invite [playerid/name]`.
  - Accept with the dialog prompt.

- **Leaving:**  
  Use `/quitfaction` to leave your current faction.

---

## Creating a Faction

- Use `/createfaction [name]` to request a new faction (costs $1,000,000).
- Wait for admin approval.
- Once approved, you become the leader and can invite others.

---

## Faction Management

### Ranks & Permissions

- Factions have customizable ranks.
- Leaders can set rank names and permissions:
  - `/adjust rank [level] [name]` – Change rank name.
  - `/adjust rankperms [level]` – Edit permissions for a rank.
- Give or change ranks:
  - `/giverank [playerid/name] [rank]` – Set a member's rank.

### Inviting & Removing Members

- `/invite [playerid/name]` – Invite a player.
- `/uninvite [playerid/name]` – Remove a member.

### Faction Communication

- `/faction [message]` or `/f [message]` – Faction chat.
- `/radio [message]` or `/r [message]` – Faction radio (IC).

---

## Faction Assets

### HQ (Headquarters)

- Buy an HQ with `/buyfactionhq` (must have permission).
- Choose from several types (warehouse, farm, lab, etc.).
- Set the HQ position with `/sethqpos [factionid]`.

### Safe

- Buy a faction safe with `/buyfactionsafe` (for item storage).
- Access the safe in your HQ with `/fsafe`.

### Vehicles

- Convert your personal car to a faction car with `/makefactioncar` (must be in the car you own).
- Park a faction car at a new spot with `/parkfactioncar`.
- Lock/unlock faction cars with `/flock [carindex]` and `/funlock [carindex]`.
- List faction cars with `/factioncars` or `/displayfactioncars [factionid]`.

### Faction Color

- Buy a unique color for your faction with `/buyfactioncolor`.

---

## Faction Commands Summary

| Command                        | Description                                 |
|--------------------------------|---------------------------------------------|
| `/createfaction [name]`        | Request to create a new faction             |
| `/invite [playerid/name]`      | Invite a player to your faction             |
| `/uninvite [playerid/name]`    | Remove a member from your faction           |
| `/giverank [playerid/name] [rank]` | Set a member's rank                    |
| `/adjust rank [level] [name]`  | Change a rank's name                        |
| `/adjust rankperms [level]`    | Edit rank permissions                       |
| `/faction [message]` or `/f`   | Faction chat                                |
| `/radio [message]` or `/r`     | Faction radio (IC)                          |
| `/buyfactionhq`                | Buy a faction HQ                            |
| `/sethqpos [factionid]`        | Set HQ position                             |
| `/buyfactionsafe`              | Buy a faction safe                          |
| `/fsafe`                       | Access the faction safe                     |
| `/makefactioncar`              | Convert your car to a faction car           |
| `/parkfactioncar`              | Save faction car's position                 |
| `/flock [carindex]`            | Lock a faction car                          |
| `/funlock [carindex]`          | Unlock a faction car                        |
| `/factioncars`                 | List your faction's cars                    |
| `/displayfactioncars [id]`     | List cars for a specific faction            |
| `/buyfactioncolor`             | Buy a unique color for your faction         |
| `/factions`                    | List all factions                           |
| `/ranks`                       | List your faction's ranks                   |

---

## Law Enforcement (LEO) Factions

- **LEO factions** (like LSPD) have special powers and commands.
- **Handcuffing:** Officers can handcuff suspects.
- **Hands Up:** Players can use `/handsup` or press `X` to raise hands.
- **Radio:** Use `/radio [message]` for LEO comms.
- **Vehicles:** LEOs have access to special faction vehicles.

---

## Tips

- Faction HQs and safes are only accessible to members.
- Faction permissions are customizable—leaders can restrict or allow features.
- Use faction chat and radio for coordination.

---

**For more help, ask in the newbie chat!**
