# tooling

## marketing/pr
- screenshot software https://getgreenshot.org/downloads/ (free, oss)
- gif software https://www.screentogif.com/ (free, oss)
- video edit software: https://www.openshot.org/  (free, oss)
- photo editing: http://www.photoscape.org



## 3d asset creation
- list of tools: https://devga.me/free/3d-graphic-applications/
  - [related reddit thread](https://www.reddit.com/r/gamedev/comments/atjuy0/simple_3d_modeling_software_for_3d_game_assets/)
- daz3d's interactive license looks compelling.



### magicaVoxel
- export process:
  - ```tab``` to world view and move to ground before export (otherwise model floats in the air)
  - defaults to 1vox=0.1f  (10 voxels per 1 meter).  This can be changed in MagicaVoxel config, but best stick to these defaults.
  - output to ```.obj``` for import into godot.
  - inside godot, you can assign your own texture.
- drawbacks:
  - can't assign your own UV's per face.  maybe some workarounds using blender as intermediate step, but annoying.

### godot game tools (*untested*)
- for easy use of mixamo animations in your game.
- https://www.gamefromscratch.com/post/2019/12/11/Godot-Game-Tools-Mixamo-To-Blender-Made-Easy.aspx
- also look at: https://godotforums.org/discussion/21624/mixamo-godot-script-for-blender#latest

## 2d art tools
- http://mypaint.org/

## IDE
use ```VSCode``` for debugging godot.  ```VS2019``` is nicer for exploring new functionality though, because it includes better intellisense (for .net framework), but debugging Mono with it seems broken.

## documentation
- diagram generation: https://www.diagram.codes/

# Research...
## news websites
- https://www.gamefromscratch.com/

## assets
- https://devga.me
- https://armorpaint.org/
- tree assets: http://www.evolved-software.com/treeit/treeit
- 3dbuzz archive, including dev art
  - https://archive.org/details/3dbuzz-archive
  - https://www.reddit.com/r/gamedev/comments/ekhzsd/3dbuzz_closing_doors_all_content_released_for_free/fddm16u/
- food 3d models: https://kenney.nl/assets/food-kit
- interesting map gen software: https://www.wonderdraft.net/
- https://opengameart.org/content/free-low-poly-game-asset-3d-blocks
- good low polly assets by single author: https://opengameart.org/content/free-low-poly-game-asset-3d-blocks
- https://craftpix.net/freebies/free-stone-3d-low-poly-models/
- paid assets at turbosquid and sketchfab.com
  - and can use unity asset store stuff too: https://www.reddit.com/r/Unity3D/comments/8j03wt/any_low_poly_3d_asset_kit_for_a_medieval_fantasy/
- itch.io: https://itch.io/game-assets/tag-3d
## shaders
- fxaa for godot: https://gist.github.com/cart/7d2da58eb28c75c0952787f29f3e562f
  - [thread on it here](https://godotforums.org/discussion/21464/no-fxaa-support-in-godot-3-1#latest)
## terrain gen
- https://github.com/Zylann/godot_heightmap_plugin
  - https://godotengine.org/asset-library/asset/380
  - 
## procedural graphics
- https://randommomentania.com/2018/11/godot-surface-tool-tutorial/?unapproved=248&moderation-hash=2983bc95ce9991e9fb4620327b69b043#comment-248
- https://stackoverflow.com/questions/10551555/need-an-algorithm-for-3d-vectors-intersection

## voxel
- https://github.com/CloneDeath/MagicaVoxel-Importer-with-Extensions/blob/master/addons/MagicaVoxel_Importer_with_Extensions/GreedyMeshGenerator.gd
- https://www.youtube.com/watch?v=i-AskdAeOnI
- https://github.com/orosmatthew/Voxelverse/blob/master/Chunk.gd

## math
- basics summary: https://godotforums.org/discussion/18480/godot-3d-vector-physics-cheat-sheet#latest

## obfuscation
- https://www.eziriz.com/reactor_features.htm
- https://www.gapotchenko.com/eazfuscator.net/features
- https://github.com/mkaring/ConfuserEx
