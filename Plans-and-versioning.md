## Versioning 
Format: v[milestone].[major].[patch]  
The current target version is 0.1.0.  
The current released version is: N/A  

Milestones are incremented when something that truly makes it a newer version happens. Typically, a new milestone is a final release.  
Majors are incremented when a set of features gets added or a series of new entities.  
Patches are incremented when smaller features, bugfixes or small tweaks occur.

If a major increments, then patches reset to 0. Similarly, when a milestone increments, majors and patches reset to 0.

## **Plans:**

- **v0.2.x**
  - Vehicle system: seats, cars, boats and a helicopter, all destroyable
  - Sound system: music playback, a couple of audio entities, and a soundcache implementation
  - Physics: brush-based physicalised objects, with map collision and player collision
  - Entities: PostActivate() and some other additional entity methods

- **v0.5.x**
  - Vehicle system: airplanes, space ships, submarines, bikes
  - Sound system: sound-emitting functions on the clientside to call FMOD instead of MSS
  - SDK: attempt to document certain things, and clean up some other things
  - Utilities: additions to the Vector class, and classes for quaternions and matrices

- **v1.x.x**
  - AI: extend abilities of certain NPCs, new AI base class
  - Computer system: basic terminal with a small set of commands
  - Entities: Extended Entity Lists, which will allow for entity I/O, clientside entity spawning, and more
  - Sound system: most serverside sound emits to call FMOD instead of MSS
  - Rendering: gait sequences for monsters