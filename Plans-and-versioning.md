## Versioning 
Format: v[milestone].[major].[patch]  
The current target version is 0.1.0.  
The current released version is: N/A  

Milestones are incremented when something that truly makes it a newer version happens. Typically, a new milestone is a final release.  
Majors are incremented when a set of features gets added or a series of new entities.  
Patches are incremented when smaller features, bugfixes or small tweaks occur.

If a major increments, then patches reset to 0. Similarly, when a milestone increments, majors and patches reset to 0.

## Alpha, beta, release candidate, final
There can exist suffixes to versions as well, such as alpha, beta and release candidate.    
**Alpha** means that new features are being developed, so there will very likely be bugs.    
**Beta** means that new features have been added, but now it's bug-hunting season.  
**Release candidate** means that there shouldn't be bugs and it's ready to be released.  
If there is no prefix, then it's **final**. 
 
Alpha, beta and release candidates typically have a number on the right, which indicates the release number. There can be multiple alphas and betas.   

Generally, patches can only increment on the final versions.

Examples:
- v0.1.0A1 - the first released version of ADM, some features are still in development
- v0.1.0B2 - the 2nd beta
- v1.2.0RC - release candidate for 1.2.0
- v1.2.0 - 1.2.0 final

## **Plans:**

- **v0.1.x**
  - Vehicle system: some chairs, couches and a prototype car
  - Sound system: music playback, a couple of audio entities
  - Physics: brush-based physicalised objects, with map collision and player collision
  - Entities: PostActivate(), PostSpawn(), OnClientJoin() and some other additional entity methods

- **v0.2.x**
  - Vehicle system: airplanes, space ships, submarines, bikes
  - Sound system: sound-emitting functions on the clientside to call FMOD instead of MSS
  - SDK: attempt to document certain things, and clean up some other things
  - Utilities: additions to the Vector class, and classes for quaternions and matrices

- **v0.5.x**
  - Scripting: the start of a C# script host
  - SDK: clientside components system, complete overhaul of the HUD system

- **v1.x.x**
  - AI: extend abilities of certain NPCs, new AI base class
  - Entities: Extended Entity Lists, which will allow for entity I/O, clientside entity spawning, and more
  - Sound system: most serverside sound emits to call FMOD instead of MSS
  - Scripting: more feature-complete C# scripting API with support for making custom entities, monsters and weapons
  - Rendering: gait sequences for monsters