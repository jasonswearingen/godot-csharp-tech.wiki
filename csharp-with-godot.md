c#
====


nuget packages
-------------

1. add nuget package to your project via VSCode, as per:
2. adjust your .csproj reference to be like:
            <PackageReference Include="Newtonsoft.Json">
              <Version>11.0.2</Version>
            </PackageReference>
   - note:    By default, tools like Nuget put ``Version`` as an attribute of the ```PackageReference``` Node. **You must manually create a ``Version`` node as shown above.**  This is because the version of MSBuild used requires this.  (*To be fixed in 4.0*)
3. run ```nuget restore```, **NOT** ```dotnet restore```, as dotnet restore can mess up your csproj.




debugging
---
only VSCode seems to work right now.  http://godotsharp.net/how-to/debug-your-mono-godot-project/



new charp projects
--------
- Unsafe code
  - put ```<AllowUnsafeBlocks>true</AllowUnsafeBlocks>``` in your ```.csproj``` file, in the ```<PropertyGroup>``` that includes ``` <TargetFrameworkVersion>```