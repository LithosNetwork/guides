# Understanding territories

Territories are player-made settlements where players join together and build a small community. You can check out existing territories with `/territories`.

## Roles

Residents in a territory can have the following roles:

- **Resident:** A player who is a member of a territory.
- **Archon:** The leader of a territory. A territory can have multiple archons, but a player can only be archon of one territory.
- **Vizier:** A trusted admin of the archon(s), with fewer permissions than an archon. This role has permission to kick residents and to deposit coins to the territory's balance.
- **Constable:** A role for players who help keep order in the territory, with limited permissions. This role has permission to invite players to the territory and permission to (un)claim chunks for the territory.

## Claiming chunks

A territory can only claim chunks at one location. Every claimed chunk has to touch another claimed chunk, so you cannot have separate regions. This keeps a territory a real community in one place.

You get 8 chunks to start off with, and 8 extra chunks for every resident. Example: A territory with 5 residents can claim 8 + (5 × 8) = 48 chunks.

Archons and viziers can access all claims within the claimed chunks of their territory.

### Teleportation

Territories have one big advantage when it comes to teleporting. Teleportation is very limited in the server, but is allowed in the following situation:
- The target location is within claimed territory chunks, and
- the player that wants to teleport is located within the same territory claim, and
- the player is a resident of that territory.

In short: Residents can teleport freely within their territory's claimed chunks.

The territory's townhall can only once be teleport to, for newly joined residents. They can teleport to it using `/t townhall`. After this first time, a waypoint will show up if the player is outside claimed territory chunks.

## Joining a territory

A territory can be set up in two ways:

- **Public:** Everyone can join.
- **Invite only:** You need an invite from an archon or vizier of the territory before you can join.

To join a territory, you can either get invited, or join a public territory with `/territory join <name>`. You can be a resident of only one territory! A territory can also have a join cost, or be free to join. Check the territory first, so you know what you pay. You can do this with `/territory info <name>`.

The creator of a territory can always join back their created territory without an invite. A situation like this can happen if the creator has previously left the territory or abandoned it.

### Becoming a resident by buying a plot

You automatically become a resident of a territory when you buy a plot inside its claim. This only happens when all of these are true:

1. The chunk is claimed by the territory.
2. The join cost of the territory is 0.
3. The buyer is not already resident of a territory: Players can only be resident of one territory. The sale is canceled if the player is already resident of a territory, if the claim is inside a territory.
4. One of the private shareholders of the selling company has territory invite permissions (constable or higher).

Archons can change this with `/archon settings plot-sale-become-resident`.

## Territory chat

Every territory has its own chat, just for its residents. Use `/t chat` to talk with them.

### Discord

Some territories have their own Discord server. Find the Discord server invite of your territory with `/t discord`.

## Frequently asked questions

## What is the difference between territories and claims?

Territories and claims cannot really be compared. Territories are made to bring players together in a small organized community. The territory can mark one area for that group of players. This has some real advantages, for example: Players can teleport freely within the territory's claimed chunks, and territory viziers can access all claims within territory claimed chunks. So, claimed chunks are just to mark the area, it doesn't have protection from damage by other players. This is where claims still play a role: All residents should still claim their own structures using a Golden Shovel. Or one big claim can be created for the territory, with subdivided claims. Normal claims are a basic feature of the server and used by every player. Territories are optional and additional to the player's experience.
