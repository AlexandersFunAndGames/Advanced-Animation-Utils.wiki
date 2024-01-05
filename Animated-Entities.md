# Animations
The first step of making an animated entity is to make some animations in Blockbench, you should already know how to do that

Once you've made your animations in Blockbench, go to `File -> Export -> Export Advanced Animations`, select the animations you want to export, then export them to your mod's project, the java file you've exported contains all of your animations as fields, ready to be used in your entity's model class

# Entity
Now that your animations are ready to be used, you can go to your entity's class

<br></br>

First, make sure your entity implements `AdvancedAnimatableEntity`, this ensures that your animations will be synced to the client side automatically if you start them on the server side

<br></br>

Next, create a final field to store your entity's AdvancedAnimationTracker, just name it something simple like "animationTracker"

`public final AdvancedAnimationTracker animationTracker;`

Animation trackers are where all of your entity's animations are stored

<br></br>

Your entity doesn't have an animation tracker yet though, so make a function like this to create your animation tracker:

```
public AdvancedAnimationTracker createAnimationTracker() {		
	AdvancedAnimationTracker newTracker = new AdvancedAnimationTracker();
	newTracker.addAnimation("idle", new EntityAdvancedAnimation(this));
	newTracker.addAnimation("walk", new EntityAdvancedAnimation(this));
	newTracker.addAnimation("attack", new EntityAdvancedAnimation(this));
	return newTracker;
}
```

Make sure to add all of the animations you've created for your entity

<br></br>

Now that you've got a function to create an animation tracker, you can use it to set your animationTracker  field in your entity's constructor

`this.animationTracker = this.createAnimationTracker();`

<br></br>

Because you've implemented `AdvancedAnimatableEntity`, you'll have to add `getAnimationTracker` to your entity's class, this should return your animationTracker field

```
public AdvancedAnimationTracker getAnimationTracker() {
	return this.animationTracker;
}
```

<br></br>

Your entity has an animation tracker now, but the animations aren't being updated yet, so you'll need to put this in your entity's `baseTick` or `tick` method:

`this.getAnimationTracker().tick();`

<br></br>

And that's all of the setup required for your entity's class! To learn what you can do with animation trackers, go to Animation Trackers and Animations

# Model

To be animated, your entity's model class has to extend `HierarchicalModel`

<br></br>

To stop the model from glitching, you'll have to add this to the top of the `setupAnim` method:

`this.root().getAllParts().forEach(ModelPart::resetPose);`

<br></br>

And to add an animation to the model, this has to be added to the bottom of the `setupAnim` method:

`AdvancedAnimations.animate(this, entity.getAnimation("idle"), CustomEntityAdvancedAnimations.CUSTOM_ENTITY_IDLE, ageInTicks);`

Make sure to do this for all of the entity's animations

<br></br>
<br></br>

And there you go, your entity is now using Alexander's Advanced Animation System!


