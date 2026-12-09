- I just realised I only work with Ultra quality side of files and didn't test the low/med/high settings and if they even work correctly or how they were implemented.

# WH3-VFX-Editor + Terry Intergration
Standalone VFX editor built on AssetEditor DN's VFX additions with patches for Terry for easy workflow and quick visual feedback.

This is standalone version to which I added many features I needed and polish. It's basically glorified .xml editor that works with WH3's *.xml files

Everything is vibe coded with Codex via chat window. App was used and tested by me and I kept adding features/changes as I stumpled on problems.


How it works:
- It was designed to work with loose files at `steamapps\common\Total War WARHAMMER III\data\vfx` there you should have your VFX xmls located. It's where terry loads loads them.
- In settings you will find destination to your Warhammer 3 installation, you need Assembly Kit intalled, that contains Terry - map editor.
- The Terry patches allow for Intergration with the app. So you can press CTRL + R inside the app and it will use Reload VFX inside terry.
- When the files you are working with in the VFX Editor are watched. When saved Terry automatically used Reload VFX so you see the effect automatically.

Small guide to your first VFX edit:
