- I just realised I only work with Ultra quality side of files and didn't test the low/med/high settings and if they even work correctly or how they were implemented.

# WH3-VFX-Editor + Terry Intergration
Standalone VFX editor built on AssetEditor DN's VFX additions with patches for Terry for easy workflow and quick visual feedback.

This is standalone version to which I added many features I needed and polish. It's basically glorified .xml editor that works with WH3's *.xml files

Everything is vibe coded with Codex via chat window. App was used and tested by me and I kept adding features/changes as I stumpled on problems.


How it works:
- It was designed to work with loose files at `steamapps\common\Total War WARHAMMER III\data\vfx` there you should have your VFX xmls located. It's where terry loads loads them.
- In settings you will find destination to your Warhammer 3 installation, you need Assembly Kit intalled, that contains Terry - map editor.
- Install the patches, those are needed to unlock Terry's disabled feature - Reload VFX (Shortcut CTRL + R), and I added new feature VFX Debug (CTRL + SHIFT + R) with  Automove for trail testing and slowing down simulation.
- The Terry patches allow for Intergration with the app. So you can press CTRL + R inside the app and it will use Reload VFX inside terry.
- When the files you are working with in the VFX Editor are watched. When saved Terry automatically used Reload VFX so you see the effect automatically.

What is effect library and wrapper?:
- In game files the only difference is is construction_type. 1 for Library and 2 for Wrapper. Library type .xml contains how the effect looks like, the Wrapper is used for using the effect from the libraries + some additional modifiers that can be added in wrapper as well to tweak the effect. It is important to use correct one so my app looks out for using correct one.
<img width="1594" height="267" alt="image" src="https://github.com/user-attachments/assets/9b0b5330-e47f-46c6-910e-bd9bcb5047e0" />


Small guide to simple VFX edit: (I will use bullet trail as example, it touched on a lot of features I added)
- We will try to make the trail shorter and various colour gradient and change picture it uses for it's effect.
- Inside `Total War WARHAMMER III\data\vfx_desc.pack` (open with RPFM) you will find We need `wh_main_weapon_trail_rifle.xml` - Wrapper, inside the Wrapper you will find that it references `wh_main_lib_trail_small_arm` - it doesn't say .xml, but it's the xml file. Extract both into `Total War WARHAMMER III\data`, because the path to the VFX is `vfx/.xml` it will extract with same folder hiearchy, after extract it should something like this (backup is my own folder I backed up for this tutorial, ignore it):
<img width="988" height="274" alt="image" src="https://github.com/user-attachments/assets/6159c3bf-2e56-4c79-8d59-eade19525767" />

- If you installed Terry patches, start terry. You should be greated with Project Wizard, select new, prefab, as that is just simple small scene.

<img width="327" height="408" alt="image" src="https://github.com/user-attachments/assets/f71ab7f5-a4db-4f04-b5d9-d2dfcdbfa311" />

- My Terry looks like this coz I customized it, it suprisingly powerful tool that doesn't sadly get much utilization from the community. It's fairly complicated to make your first working map for newbie. You can add toolbars in View -> Toolbar
<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/37df2741-194f-44a3-a0e3-e146d4513407" />

- Add toolbar for Camera and Entity creation (Visual)
<img width="566" height="241" alt="image" src="https://github.com/user-attachments/assets/2968b752-f18d-46c5-b742-a9dddde01cca" />

- Select Battle Debug camera, now you will have similar controls like in game.
<img width="208" height="225" alt="image" src="https://github.com/user-attachments/assets/b98110f6-fe67-4861-ae39-9fa818e1ce34" />


