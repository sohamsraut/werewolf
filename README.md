# werewolf
One Night Ultimate Werewolf implementation as a web app
TODO: add

## System I've designed so far

*States*:
- server:
    - roles: rolename, desc, actions, isGood, isBad
    - Actions: swap/steal etc
    - games: obj of room id -> playerlist
    - playercount: for diagnostic informaiton
    - assignrole: for game start, random assign roles

- user: name, role, isHost, roomid, logs, vote
- game: roomid, playerlist, host (not reqd), rolelist (order of wakeup would be nice), phase (create/start/night/day/voting/endgame), timerlimit, votelist, log

*Game flow*:
- create:
    - host creates room
    - players join room
    - take to role selector
- start:
    - host starts game
    - players are assigned a role (random)
- night:
    - roles are revealed to the players
    - wake up roles in order of game (specified by engine)
    - roles do their tasks (swap/steal/reveal/anything)
          - fun little concept: make a minigame to keep people occupied in the meantime
- day: start a timer (5-10min) for players to discuss, display all roles in the game and their descriptions
- voting: end of day, all players must vote, proceeds after everyone has voted and confirmed
- endgame:
    - reveal if majority vote isBad, villager win if yes, ww win if minion
    - show log data (data collected during start, night, day, voting)
    - restart game: preserve room id on server, goto role selector
    - exit game: delete room id on server
 
edge case: lone minion -> reassign to lone ww since lose-lose for village otherwise
