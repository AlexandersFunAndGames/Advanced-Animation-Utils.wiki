### This page covers the basics on animation trackers and advanced animations

# AdvancedAnimation

An interface implemented by advanced animations, you can use this to create your own types of advanced animations if the default ones aren't enough

# AdvancedAnimationTracker

Used to store and manage animations, contains 2 methods that you'll be using a lot:

- `addAnimation(String name, AdvancedAnimation newAnimation)` used to add a new animation to the animation tracker, `name` is the name of the animation, and `newAnimation` is the animation itself. This method should only be used when creating a new animation tracker

- `getAnimation(String name)` returns an `AdvancedAnimation`, `name` is the name that was used when the animation was added using `addAnimation`

# AbstractAdvancedAnimation

Used as a base by all of the types of advanced animation included in Alexander's Advanced Animation Utils, contains 5 methods that you'll be using a lot:

- `start(float animationLength, int transitionSpeed)` used to play the animation, `animationLength` is how long the animation will play for, and `transitionSpeed` is the amount of time in ticks that the animation takes to fade in or out, automatically syncs to the client side

- `startLooping(int transitionSpeed)` used to play the animation, the animation won't stop until `stop` is used, `transitionSpeed` is the amount of time in ticks that the animation takes to fade in or out, automatically syncs to the client side

- `stop(int transitionSpeed)` used to stop the animation, `transitionSpeed` is the amount of time in ticks that the animation takes to fade out, automatically syncs to the client side

- `progress()` returns the time in seconds that the animation has been playing for

- `isProgressAt(float progress)` returns true if the amount of time in seconds that the animation has been playing for matches `progress`

# EntityAdvancedAnimation

Extends `AbstractAdvancedAnimation`, requires an entity in the constructor, this entity is used to sync the animation's data to the client side