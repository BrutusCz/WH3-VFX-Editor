- I just realised I only work with Ultra quality side of files and didn't test the low/med/high settings and if they even work correctly or how they were implemented.

# WH3 VFX Editor + Terry Intergration
Standalone VFX editor built on AssetEditor DN's VFX additions with patches for Terry for easy workflow and quick visual feedback.

This is standalone version to which I added many features I needed and polish. It's basically glorified .xml editor that works with WH3's *.xml files

Everything is vibe coded with Codex via chat window. App was used and tested by me and I kept adding features/changes as I stumpled on problems.


How it works:
- It was designed to work with loose files at `steamapps\common\Total War WARHAMMER III\data\vfx` there you should have your VFX xmls located. It's where terry loads loads them.
- In settings you will find destination to your Warhammer 3 installation, you need Assembly Kit intalled, that contains Terry - map editor.

<img width="626" height="390" alt="image" src="https://github.com/user-attachments/assets/d85e2bda-b9c4-457f-8656-e9223b920c88" />

- Install the patches, those are needed to unlock Terry's disabled feature - Reload VFX (Shortcut CTRL + R), and I added new feature VFX Debug (CTRL + SHIFT + R) with  Automove for trail testing and slowing down simulation.
- The Terry patches allow for Intergration with the app. So you can press CTRL + R inside the app and it will use Reload VFX inside terry.
- The files you are working with in the VFX Editor are watched. When saved Terry automatically used Reload VFX so you see the effect automatically.

What is effect library and wrapper?:
- In game files the main difference is construction_type. 1 for Library and 2 for Wrapper. Library type .xml contains how the effect looks like, the Wrapper is used for using the effect from the libraries + some additional modifiers that can be added in wrapper as well to tweak the effect. It is important to use correct one so my app looks out for using correct one.
<img width="1594" height="267" alt="image" src="https://github.com/user-attachments/assets/9b0b5330-e47f-46c6-910e-bd9bcb5047e0" />


Small guide to simple VFX edit: (I will use bullet trail as example, it touched on a lot of features I added)
- We will try to make the trail shorter and various colour gradient and change picture it uses for it's effect.
- Inside `Total War WARHAMMER III\data\vfx_desc.pack` (open with RPFM) you will find We need `wh_main_weapon_trail_rifle.xml` - Wrapper, inside the Wrapper you will find that it references `wh_main_lib_trail_small_arm` - it doesn't say .xml, but it's the xml file. Extract both into `Total War WARHAMMER III\data`, because the path to the VFX is `vfx/.xml` it will extract with same folder hiearchy, after extract it should something like this (backup is my own folder I backed up for this tutorial, ignore it):
<img width="988" height="274" alt="image" src="https://github.com/user-attachments/assets/6159c3bf-2e56-4c79-8d59-eade19525767" />

- If you installed Terry patches, start terry. You should be greated with Project Wizard, select new, prefab, as that is just simple small scene. If not, under File -> New you can make new map. The patches added under Debug -> VFX Reload and VFX Debug entires

<img width="327" height="408" alt="image" src="https://github.com/user-attachments/assets/f71ab7f5-a4db-4f04-b5d9-d2dfcdbfa311" />

- My Terry looks like this coz I customized it, it's suprisingly powerful and polished tool that doesn't sadly get much utilization from the community. It's fairly complicated to make your first working map for newbie and map making is not very big for WH3, Attila map making tools are absolutelly terrible compared to WH3 Terry.
- You can add toolbars in View -> Toolbar
<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/37df2741-194f-44a3-a0e3-e146d4513407" />

- Add toolbar for Basic, Camera and Entity creation (Visual). (Logical) is not needed for this.
<img width="566" height="241" alt="image" src="https://github.com/user-attachments/assets/2968b752-f18d-46c5-b742-a9dddde01cca" />

- Go to View -> Settings -> View 3D and make sure VFX settings is on Ultra.
<img width="460" height="882" alt="image" src="https://github.com/user-attachments/assets/3e3c539e-4d65-41f1-a676-bcceabd926aa" />


- On the Basic Toolbar, select Battle or Battle Debug camera, now you will have similar controls like in game. Battle camera has height rescritons so it's nice to get you to the ground fast.
<img width="208" height="225" alt="image" src="https://github.com/user-attachments/assets/b98110f6-fe67-4861-ae39-9fa818e1ce34" />

- On the Entity Creation (Visual) toolbar select VFX. Also can be done via Tools -> Entity Creation (Visual) -> Create VFX
- That should bring up Tool Properties window where you can select the VFX. Here you can place the VFX to get visual feedback on our changes. You can find here `wh_main_weapon_trail_rifle`, place it.

- On basic toolbar you can also find View types to show the selection boxes. The left one hides them.
<img width="1000" height="802" alt="image" src="https://github.com/user-attachments/assets/26889e64-cd5c-46ef-9fba-48b32cbe6802" />

- I recommend briging up the VFX higher, because trail automove + follow camera can you make dizzy close to the ground.
- With effect selected we can use some of the VFX debug features. Bring it up by Debug -> VFX Debug or CTRL + SHIFT + R

- Set up automove, now we can see the trail moving nicelly. You can hold CTRL while crolling for smaller camera steps. You can also select loop so it moves only in one direction. You might noticed the black line of the VFX, that's dev's trick so the trail is more visible on againts white background.
<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/402bc5e5-edca-48b8-82d9-d58f82612e59" />

- Open WH3 VFX Editor and I like to work like this. 
- <img width="2560" height="1389" alt="image" src="https://github.com/user-attachments/assets/bfde3781-f001-49d7-b057-a9195e7d3f66" />

- Since the really interesting changes happen in Library, we won't be editing Wrapper. Open with the app `wh_main_lib_trail_small_arm.xml`, you can check on the wrapper to see which emitters are really used, you can see that the effect uses only 100ms emitter from the library. 
- <img width="1309" height="1378" alt="image" src="https://github.com/user-attachments/assets/2e9d6e06-9788-43a1-8419-9641c0678ed7" />

- I realised that game Terry loads the original files, to load our modded ones we need to rename them. So rename both files, add suffix to both _mod, so `wh_main_weapon_trail_rifle_mod.xml` and `wh_main_lib_trail_small_arm_mod.xml`. Open the Wrapper and edit the path to library. Just be aware that futher screenshots still use non _mod files which terry ignores.
<img width="1309" height="1378" alt="image" src="https://github.com/user-attachments/assets/956118a9-cc5a-4407-9899-a2187ab5e15c" />

- Also select the VFX inside the terry and rename it.
<img width="440" height="91" alt="image" src="https://github.com/user-attachments/assets/8f176afd-74c8-45a1-bbec-0954d9fe3081" />

- First change will be ParticleLifeTime, this can be also edited in Wrapper and honestly. If you want to share the mod, it's best to do in there. You need to understand that in library, all effect using this will be affected. But in wrapper, only the `wh_main_weapon_trail_rifle` will be affected.
- You can group channels for easy edit of x_min and x_max since they have same values anyway. Let's change the value from 0.13 to 0.03, after saving you can see the terry window updated.
<img width="1309" height="1378" alt="image" src="https://github.com/user-attachments/assets/cb7697e9-5fb3-45c6-a313-94ee7880520a" />

- Now to the feature I am really so happy with. On the left hiearchy tree select vs_cell_texture, there you can see highlighted the cell the effect uses. Something I could not wrap my head around ever without this app. Left click can move the cell, it's a bit tricky to get what you want, but if you tweak values long enough, I think you will start to understand how the cells work. Futher edits also are done with values above the picture. Clicking only moves the box.
- <img width="1309" height="1378" alt="image" src="https://github.com/user-attachments/assets/cc6395de-bc06-43cd-adad-b1d1f16bebd3" />

- Let's just click on this cell for testing.
- <img width="1309" height="1378" alt="image" src="https://github.com/user-attachments/assets/99766b30-49f4-44a3-a89c-dd15b9be3d46" />

- Let's move on the vs_colour, this tab is something I designed with AI probably the longest, a lot of needed to be done for something easy, intuitive and quick to use. Instead of just editing numbers you can see in the expanded view.
- <img width="1309" height="1378" alt="image" src="https://github.com/user-attachments/assets/3e4f32f5-ca4c-4213-bfb5-cb4074923db1" />

- You can click on group here, select lowest RPG as leader. So we don't have to do everything twice for min and max RGP. With some quick edits I made something like this.
- <img width="2560" height="1384" alt="image" src="https://github.com/user-attachments/assets/fd621784-667c-4f09-a27c-60127ebf4fa6" />

- Let's now get it into our game and test it. This is a bit akward because the the _mod renaming. I now realise this is not the most practical. I developed this tool to make new VFX, not to edit vanilla ones. I do ofc use vanilla effect or build on them. But I copy the emitters to my effects to edit them. For simplicaity. Let's remove the siffix _mod suffix now. And also remove it from wrapper. Make quick VFX mod with RPFM. You can just right click on the mod name in tree, add folder and click on VFX folder.
- <img width="474" height="228" alt="image" src="https://github.com/user-attachments/assets/ace62011-bf87-4789-8af1-f2a97f00f2ad" />

- And there it is in game:
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/6e5e76c0-2454-4644-90e6-b5db594465ff" />

- This is just set up guide for start. But you can spend hours making one VFX or even dozens. For example this is WIP mod's explosion impact effect for I made for mortars. I can hope only that the app/program works well enough for you. I didn't test all types of vfx modding yet and also not those quality settings. With PoE2 behind the corner... there won't be much productivity for month or two for me.
Video link: https://github.com/user-attachments/assets/59d67248-7fb3-435f-bcf4-5551a3b07829











 
