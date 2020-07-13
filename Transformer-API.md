The transformer api is for mass-asm, for when you need the ability to transform all classes loaded by the KnotClassLoader.

<sup>*some classes are still out of your control, like the stdlib and floader, and minecraft lib classes (though the last one can be hacked around)*</sup>

The relevant class for this api is `TransformerApi`, for best results, call this in a [PrePreLaunch](https://github.com/Devan-Kerman/GrossFabricHacks/wiki/Super-Early-Init) entrypoint.

an example:
```java
TransformerApi.registerPreMixinAsmClassTransformer((name, node) -> {
   // 'node' is an ASM ClassNode, and 'name' is the internal name of the class
})
```