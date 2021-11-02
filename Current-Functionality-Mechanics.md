This is what the template currently has

- pickup weapon ability that unlocks
  - melee attack
  - ranged attack
- breakable walls [ only via melee attack ]
- player damage via falling to death (1 heart gets emptied)
- player health with display (5 hearts)

### info to user
- there are blocks we can use to tell the player things / dialogue display

### enemies
- ranged enemy that spits a projectile in a small arc at hero
- melee enemy that pauses before it lunges at player

### bosses
- there is a boss with a shield
- it has 3 stages
- each stage can add moving platforms and i think also adds another attack for boss
- shield can only be destroyed with ranged
- boss health can only be destroyed with melee
- boss has intro animation and big death animation

### scenes / level movement
- decent sized levels that when moving to edges will load next section
  - hero can move back and forward between these

### moveable objects
- there is a square object (5 player width and 1 player height about) that can be pushed and have gravity applied
  - can be pushed over a pool of acid in order to get across
  - can be pushed over a floor pressure plate to activate trigger(s)

### health
- pool of lava / bubbling acid that currently kills player and removes 1 health, player spawns back to a checkpoint
- no fall damage
- spikes on ground will injure player with animation + 1 lost health icon
- box-looking crates that when walked over: break and fill an empty heart

### triggers
- key (3 possible) pickups that move camera to a tomb that unlocks at 3 total keys
  - with all 3 keys -> the tomb is a portal that can teleport player to another stage / section
- static objects 
  (lights / lamps)
  - when hit with ranged attacks light up (currently can open / unlock new areas with a sliding door for example)
  - can also be activated by dropping moveable objects through / over them
  - cannot be activated via melee
  - can trigger camera movement to show player what has opened / unlocked etc.
  - can trigger moving platforms
  (floor pressure plate)
  - can be triggered by player standing on it 
  - can be triggered by moving a moveable object over it
  - can control things like moving platforms