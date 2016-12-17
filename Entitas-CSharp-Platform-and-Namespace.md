If you want to generate for Entitas-CSharp please add following statement at the beginning of an `ecs` file.

```
platform entitas_csharp_light
```
The platform name currently contains `light` postfix because it is meant to be light non destructive replacement for current reflection based code generator for Entitas-CSharp. The postfix might be dropped, or there will be another code generator version which will explore more disruptive ways.

```
namespace MyGame
```

Put this statement below `platform` statement if you want the generated code to be in a namespace.