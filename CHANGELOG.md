# Changelog

Players on different versions cannot play together (the host refuses the connection). The version is the
network protocol number (`PROTOCOL_VERSION` in `core/Protocol.h`), shown in the Multiplayer window title.
KenshiMP's own history is in [docs/upstream-kenshimp/CHANGELOG.md](docs/upstream-kenshimp/CHANGELOG.md).

## v1024

- **Less delay between worlds in fights:** NPCs close to a client (under 80 units) are sent 20 times a
  second instead of 10, so the client plays them ~100 ms closer to the host's world; states carry a precise
  timestamp and their arrival is stamped by the network thread (not by the next game frame), and the network
  thread no longer waits up to 16 ms (Windows timer) before sending. Less measured jitter = shorter render delay.
- **No duplicated or lost items around a loading screen:** a transfer (loot, give, ground pickup) that reaches a
  player whose world is loading was silently dropped, so the taker kept the item and the owner too; it is now
  refused and undone on the taker's side.
- **A client far from the host is no longer in an empty world:** the host only gave a body to a client's
  characters within 2500 units of its own, and used those bodies to decide where to keep the world loaded and
  which NPCs to send. Far away, nothing was sent while the client's own population stayed switched off. The
  host now uses the positions the client reports and keeps that region loaded.
- **No more invisible NPCs:** an NPC the host announced once but that could not be created on the client (or
  whose body the client's engine removed) is spawned again from its next state.
- **Copies keep fighting their owner's opponent:** a copy whose own combat AI dropped its owner's target, or
  turned to someone else, is sent back to it (checked every 1.5 s), instead of only when the target changed.
- **Hits between threads:** the "our own call" flags of the damage hooks are now per thread; the engine's
  worker thread could slip a hit through while the main loop mirrored an owner's damage.
- **Reloads between two frames** (the squad never seen empty) are detected through the new player faction,
  so the others get MSG_RESYNC instead of keeping the old world.
- **A world NPC you take over is seen by everybody:** a bandit you carry off, cage or loot was handed to you
  and removed from the host's world, then existed in your world only. It is now streamed like your own
  characters (in its real faction), so the host and the others see it, carried, caged or lying there.
- **Carried bodies travel in every world:** the carrier's state says whom it carries and its copies carry the
  same body (your own wounded, a captive, a player lifted by the host's NPC). Before, the carried copy stayed
  on the ground while the carrier's copy walked away.
- **An item one of the host's NPCs picks up is gone for its owner too:** a client's drop taken by an NPC in the
  host's world stayed on the ground in the client's world (and in the NPC's hands on the host).
- Recruiting / carrying a world NPC: the host accepts the hand-over within 200 units (was 60); a refusal left
  the NPC twice.

## v1023

- **The host's ground is shared:** items lying on the ground in the host's world around a client (NPC drops,
  items in ruins) are shown to that client at the same spot and can be picked up like any drop; the client's
  own randomly rolled ground loot around its characters is removed (never near its own buildings, never
  what it dropped itself). `world_ground=1`.
- **Bags on the ground** share their content while they lie there: what one player takes or puts in is
  validated by the bag's owner and seen by everybody.
- **Town containers whose zone the host has not loaded** are loaded by the host and their content is sent
  once they are there (was: an empty container).

## v1022 — first public release

Built on KenshiMP v18. Changes:

- **Sneaking** is shown to other players.
- **Furniture and lights:** towns a client loads while connected keep them (`populateBuilding` is no longer
  blocked on clients; `block_building_populate=1` restores the old behaviour).
- **Town life:** bar patrons and resting townsfolk are mirrored, so NPCs sit as on the host.
- **Doors and gates** follow the host's world: open, closed, locked; a door a client lockpicks is unlocked
  for the host too (`door_sync`).
- **Knock-outs and deaths** of a copy are decided by its owner only: the copy is knocked down, held down,
  woken up, and a death decided in the wrong world is undone.
- **Carrying bodies:** lifting or putting down another player's character (by a player or by the host's
  NPCs) is replayed in the owner's world; a downed copy nobody carries stays where its owner lies.
- **Healing:** first aid and doctoring on another player's character reach the real one.
- **Posture, beds, cages:** crawling, playing dead, in a bed, in a cage, on a prisoner pole travel with the
  character; beds and cages are applied with the engine's own functions.
- **Thefts and crimes:** the crime a client's character commits in the host's world reaches the host's copy,
  in front of the host's NPCs; a theft from a town container is judged by the host from the container's
  owner. Crimes between players are not crimes for the engine (no guards against a player who fights or
  robs another player).
- **Diagnostics:** clients' log lines in the host's log (`share_logs`); host console window outside the game
  (`host_console`, `/console`); RESYNC button and `/resync`.
- **Stability and speed:** engine hooks only record events, the main loop handles them (Kenshi runs damage
  and medicine on its AI worker thread); lighter per-frame work for copies and replicated NPCs.
- Update messages point to the release page; KenshiKin refuses to start next to KenshiMP.
