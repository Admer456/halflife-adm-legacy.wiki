At the moment, ADM can only be built on Windows, but Linux support will come sometime soon.  

## Building - Windows
Building for Windows is easy:
1) Download or clone the repo
2) Open the solution file in projects/vs2017/
3) Build "Client" and "Game"
4) Copy-paste cl_dlls and dlls folders from bin/Debug or bin/Release to your mod folder

## Compatibility
Albeit untested, VS2019 should work fine on the VS2017 projects, even with the latest toolset.  
Since this is based on HL SDK 2.4, older GoldSRC builds and WON Half-Life are **not** supported!  

## Dependencies
There are several dependencies which are bundled with ADM, so you don't need to download them separately.  
However, you must agree and comply with their licences:   

FMOD sound system - https://github.com/Admer456/halflife-ADM/blob/master/external/fmod/LICENSE.TXT  
Bullet physics API - https://github.com/bulletphysics/bullet3/blob/master/LICENSE.txt  
ImGui user interface library - https://github.com/ocornut/imgui/blob/master/LICENSE.txt  