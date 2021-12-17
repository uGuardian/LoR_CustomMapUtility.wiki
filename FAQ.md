# No overload for method "Remove" takes 2 arguments
You should open up your csproj file in notepad and manually reference `mscorlib.dll` which is located in the Managed folder of LoR.
```xml
<Reference Include="mscorlib">
  <HintPath>(LoR Directory)\LibraryOfRuina_Data\Managed\mscorlib.dll</HintPath>
</Reference>
```