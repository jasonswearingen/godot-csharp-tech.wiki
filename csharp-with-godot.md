using this in your godot project
====
1. use a Mono version of Godot 3.2
2. Change your ```yourproject.csproj``` to use ```.NET Framework v4.7.2```
  - This is because this code uses .NetStandard 2.0 libraries.  
  - If you still get build errors because of things like ```Span<>``` missing, you need to uninstall your nuget packages and reinstall
3. If you are still having problems, try out one of this repo's ```demo-projects``` and make sure that works.



nuget packages
-------------

generally [follow the instructions here](https://docs.godotengine.org/en/latest/getting_started/scripting/c_sharp/c_sharp_basics.html#using-nuget-packages-in-godot) but you need to adjust it based on the following:  (*FYI, [pull request to the docs repo has been made](https://github.com/godotengine/godot-docs/pull/3038)*)
1. add nuget package to your project via VSCode, as per:
2. adjust your .csproj reference to be like:
            <PackageReference Include="Newtonsoft.Json">
              <Version>11.0.2</Version>
            </PackageReference>
   - note:    By default, tools like Nuget put ``Version`` as an attribute of the ```PackageReference``` Node. **You must manually create a ``Version`` node as shown above.**  This is because the version of MSBuild used requires this.  (*To be fixed in 4.0*)
3. run ```nuget restore```, **NOT** ```dotnet restore```, as dotnet restore can mess up your csproj.




debugging
---
- VSCode debugging  http://godotsharp.net/how-to/debug-your-mono-godot-project/
- VS 2019
  - can use vs2019 to debug: https://docs.godotengine.org/en/stable/getting_started/scripting/c_sharp/c_sharp_basics.html#configuring-vs-2019-for-debugging

- get godot to open your cs files in VS2019: https://www.reddit.com/r/godot/comments/eyygbg/a_solution_to_connect_godot_and_visual_studio/

new charp projects
--------
- setting up your ```.csproj``` guide ***(REALLY GOOD!)***: https://giulianob.svbtle.com/godot-csharp-setup
- Unsafe code
  - put ```<AllowUnsafeBlocks>true</AllowUnsafeBlocks>``` in your ```.csproj``` file, in the ```<PropertyGroup>``` that includes ``` <TargetFrameworkVersion>```

# Jittering / Stuttering
Beware the GC!  For the Ball Run demo project, here are ways I removed stutter:
1. unlock VSync.
2. VSync, but also call ```GC.Collect(GC.MaxGeneration, GCCollectionMode.Optimized, false, false);``` every frame

conversely, if you have VSync without calling ```GC.Collect()``` you will see jitter.  Not sure why VSync causes problems with normal GC collections.

**also** look into interpolation issues from physics process to render process

# Profiling
profiling seems broken.  maybe the jetbrains tool works?  will try when i can.
- https://godotengine.org/qa/55525/how-do-you-profile-mono-projects
  - https://github.com/godotengine/godot/pull/34382
  - https://github.com/godotengine/godot/pull/26513

# other projects

- Gladiator 2094:  Godot FPS made with C#
  - https://www.reddit.com/r/godot/comments/eprdar/made_an_fps_using_only_godots_c_beta_download/
  - https://github.com/CathodeRayBlues/Gladiator-2094
