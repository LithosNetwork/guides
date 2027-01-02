# Creating and managing a territory

Territories are player-made settlements where players join together and build a small community. To create a territory, you need to be at least level 50 on survival.rocks. Once reached, perform the following steps:

- Create a banner as flag for your territory.
- Hold the flag in your main hand and run `/create territory`.
- Go to the link provided in chat.
- Choose a name and color for your territory.
- Sign the "contract" with a fictional signature.

Creating a territory costs 500 coins.

## Roles

There are 3 roles within a territory that a resident can be promoted to:

- **Archon:** The leader of a territory. A territory can have multiple archons, but a player can only be archon of one territory.
- **Vizier:** A trusted admin of the archon(s), with fewer permissions than an archon. This role has permission to kick residents and to deposit coins to the territory's balance.
- **Constable:** A role for players who help keep order in the territory, with limited permissions. This role has permission to invite players to the territory and permission to (un)claim chunks for the territory.

## Claiming chunks

A territory can only claim chunks in one location. Every claimed chunk has to touch another claimed chunk, so you cannot have separate regions. This keeps a territory a real community in one place.

You get 8 chunks to start off with, and 8 extra chunks for every resident. Example: A territory with 5 residents can claim 8 + (5 × 8) = 48 chunks.

Archons and viziers can access all claims within the claimed chunks of their territory.

## Permissions

Here is a list of permissions of who has access to what.

| Permission | Archon | Vizier | Constable | Resident |
| -- | -- | -- | -- | -- |
| Manage the territory with /archon | ✅ | ❌ | ❌ | ❌ |
| Access all claims within the territory's chunks | ✅ | ✅ | ❌ | ❌ |
| Kick residents | ✅ | ✅ | ❌ | ❌ |
| Deposit coins to the territory | ✅ | ✅ | ❌ | ❌ |
| Invite players to join | ✅ | ✅ | ✅ | ❌ |
| (Un)claim territory chunks | ✅ | ✅ | ✅ | ❌ |
| View the territory balance | ✅ | ✅ | ✅ | ❌ |

## Commands

### /territories

Show all territories within survival.rocks.

### /territory (or /t)

This command is mostly used by residents, but also has a few features that can be used by constables and viziers.

### /archon

This command can only be used by archons (the leaders of a territory) to manage the territory. Use this command for the following:

- **/archon promote, /archon demote:** Promote or demote residents.
- **/archon public:** Change the join access to public or invite-only.
- **/archon plot-sale-become-resident:** Allow players to join the territory by buying a plot.
- **/archon join-cost:** Change the join cost to join the territory for non-residents.
- **/archon color:** Change the color of the territory.
- **/archon discord-invite:** Set or update the Discord invite of the territory.
- **/archon payout-residents:** Pay all residents in the territory a specific amount of coins.
- **/archon set-townhall:** Set one of your markers to be the townhall of the territory.
- **/archon set-territorial-terms:** Update the territorial terms, used to show information to residents.
- **/archon withdraw:** Withdraw coins from the territory balance.
- **/archon update-flag:** Hold a banner in your main hand to update the territory's flag.
- **/archon change-name:** Change the name of the territory.
- **/archon resign:** Demote yourself within the territory. There needs to be another archon in the territory for this to work.
- **/archon abandon:** Kick everyone from the territory and leave it behind with 0 residents.
