Core Gameplay Document

for

Project Name: Infinity ∞

The Core Gameplay Document	3

Document History	3

Contact Information summary	3

Version Control History	3

Game Design Summary	4

Our mission as a project team is to create a nuanced, gameplay-driven space shoot 'em up arcade game. We will create a video game in which aesthetic frames a gripping gameplay experience.  The player will encounter, learn, and master the destruction of repeated patterns of alien invaders.  We chose _Infinity_ for development because of this opportunity to execute a high-level design goal.  We seek to create a repetitive yet challenging enemy grouping pattern system that can be conquered through dynamic emergent behaviors. In order to define the world and gameplay of _Infinity_ the design team split development into four key phases.

 The whole development team participated in the first early world-building and gameplay development phase.  The team completed the early world-building and gameplay development phase; however, world-building and gameplay creation are not confined to this phase alone as they permeate other phases as well.  We enumerated the central gameplay features according to the norms of the space shoot 'em up arcade genre.  Guided by those gameplay features, we developed the (THINK OF A WORD FOR HERE) attributed to _Infinity_.  

The following three phases--coding and gameplay formulation, music composition, and art and aesthetic creation--are occurring in parallel.  Zachary Bourgeois serves as lead artist and production designer.  Nati Young creates musical compositions and foley for _Infinity_.  Aaron Schiler, Justin Hester, and Joshua Koenig preside over project coding and gameplay design.  The development team split according to specialization on  (DATE) , and each sub-team contributor works on sub-team projects.  The artist, composer, and the programmers all work in sub-teams and each team sets their own design pace and sub-goals.  Once a week a member from each sub-team presents his or her work for integration, and the reconvened project team votes for proposition approval.  Our hierarchical design team organization guarantees individual participation in project version control; however, the conflicting parties will defer to Justin Hester's judgement for conflict resolution as he serves as the project lead.

The following chart depicts design workflow and project timeline:



Project Background	4

Game Concept Overview	5

Design Goal Prioritization	5

Game Overview and Business Context	6

Gameplay Features	6

Franchise Targets	6

Target Hardware / Platform	6

Target Genre	6

Target Age Rating	6

Target Audience	6

Competitive Analysis	7

License & IP Usage	7

Game Scope	8

Game Scope Overview	8

Game Systems	9

Game World	9
          The "world" this game takes place, is in space. The player is a spaceship that has to navigate through space for as long as possible without being destroyed. Within this space there are certain obstacles that need to be avoided or destroyed. The player has to navigate around or shoot through asteroids. Enemey ships also apear trying to shoot at the player. The player must avoid the enemy fire, while shooting them to earn points. In the world of this game, there will also be different wormholes, the player can choose to enter or avoid. These worm holes are color coordinated to alter the game in some form or another.

Gameplay & Mechanics	11

Tutorial System / Training	12

Camera System	12

Enemies / Combat	12

Story & Narrative	12

Audio & Sound Effects	14
    The audio and sound effects of the game are an arcade style. The audio is inspired by some very classic space arcade games such as Galaga and Space Invaders. There are two elements of the audio. The background music which will be constant throughout the game, and the sound effects which will occur with the different transformations and user interactions. There is a specific sound effect for each specific game event, such as the destruction of the different ships, destruction of asteroids, as well as entering worm-holes.

Technical Specialization Requirements	15

Physics	15  
     Our physics system consists mainly of two main physics interactions, collisions and movement in a space.  Our ship only moves up and down inside of its 5 assigned possible locations, the 5 lanes inside the game, instead of having a free range of movement.  The movement inside the game will happen on a 1-to-1 ratio with key presses on the controller.  The ship moves one space in the direction indicated by the last input directional key.  Other movement inside the game consists of projectiles from the ship and the other objects moving towards the ship inside the lanes (enemies, debris, portals).  These objects move in a straight line along the path of the lane at a set speed until they collide with another object or pass off the screen.  The projectiles move from away from the ship until they collide with either an enemy or debris and will be destroyed upon collision.  Enemies and Debris move toward the ship and are destroyed after colliding with enough projectiles or when they hit the player's ship.  Any object in the game that moves beyond the bounds of the screen is also destroyed.

Lighting Models	15

Art Style	15
         This game is based on the classic arcacde, 8-bit art style. Since this game has a simple concept like many of the arcade games of the 1970s and 80s, it only makes sense to follow their style. Games like Space Invaders, Galaga, ect. had a simplistic art style that got the idea across of what they were trying to portray. Even though games have come a long way in terms of art. This art style gives a sense of nostalgia that people realy enjoy. Certain newer games like Undertale have done this to tremendous success. The player's ship, enemies, asteroids, and wormholes will all be colorful pixles that portray exactly what they are. As the great architect Mies van der Rohe put it, "Less is more".

Design Development Structure	17

Game Design Pipeline
