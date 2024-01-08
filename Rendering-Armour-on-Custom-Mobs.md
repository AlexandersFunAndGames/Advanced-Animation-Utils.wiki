Usually, only mobs with `HumanoidModel`s can be made to wear armour, but with Alexander's Advanced Animation Utils, you can make all of your mobs wear armour!

First, create two `ModelLayerLocation`s, one for the inner armour layer, and one for the outer armour layer. Then register them using `AdvancedArmourLayer::createInnerArmourLayer` and `AdvancedArmourLayer::createOuterArmourLayer` for the inner and outer layers respectively

Next, go to your mob's model class and make it implement `AdvancedArmourWearingModel`, this requires you to add the `translateArmour` method to your model class. 

Now, in `translateArmour`, for each type of `ArmourModelPart`, move the armour piece to the desired model part using `ModelPart.translateAndRotate`, and use `PoseStack.translate`, `PoseStack.scale` and `PoseStack.mulPose` to adjust it to fit over the model part

Now, go to your mob's renderer class and call `AdvancedArmourLayer.addCustomArmourLayers` in the constructor using the `ModelLayerLocation`s from earlier, and your mob is now able to render the armour that it's wearing!