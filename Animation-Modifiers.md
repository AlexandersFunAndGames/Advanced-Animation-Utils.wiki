# About Animation Modifiers
Animation modifiers are the Alexander's Advanced Animation Utils equivalent of Molang queries. Molang is an extremely powerful tool that originated in Minecraft: Bedrock Edition, and allows animations to contain maths expressions.

Molang is also supported by GeckoLib, and is probably GeckoLib's most powerful tool. So good, in fact, that once you've tried Molang, you can _never_ go back. Which is why Alexander's Advanced Animation Utils also contains its own version of Molang, in the form of animation modifiers

# How To Use Animation Modifiers
To make an animation that can use animation modifiers, just make a normal Molang animation in Blockbench, and export it using the Alexander's Advanced Animation Exporter plugin

If your animation uses any Molang queries that aren't included in the Default Animation Modifiers list below, you'll have to add the modifiers yourself

To add a modifier to a single animation, use `myAnimation.getModifiers().put(String name, float modifier)`, where `myAnimation` is the animation, `name` is the name of the Molang query you used in the animation (not including the .query at the start), and `modifier` is the float that you're using as a modifier

To add a modifier to all of the animations in an animation tracker, use `myAnimationTracker.addModifierToAllAnimations(String name, float modifier)`, where `myAnimationTracker` is the animation tracker, and `name` and `modifier` are the same as in the example above

# Default Animation Modifiers
- `anim_time` (query.anim_time in Blockbench), the amount of time the animation has been playing for
- `life_time` (query.life_time in Blockbench), the amount of time the animated object has existed for