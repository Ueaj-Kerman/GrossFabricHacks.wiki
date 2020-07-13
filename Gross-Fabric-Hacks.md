Welcome to the GrossFabricHacks wiki!

GrossFabricHacks provide solutions to real problems

Usecases:
When a method can be overriden by multiple classes (that can be extended by mods), and it is not abstracted (like Block - BlockState) and not all implementations of it call super and is called everywhere in the code and possibly by mods, then there is no way to reliably fire an event for every invocation of the method. One example of this is Entity#damage, to my knowledge it is impossible to make a reliable EntityDamageEvent without the ability to transform all classes.

Transforming library classes can be done with GrossFabricHacks, this can't normally be done in fabric because the libraries in question can be part of the classpath already, along with some other problems I don't actually understand. But you can always hack around it and that's what I've done.