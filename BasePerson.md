BasePerson is a framework for developing moving characters which can be controlled by AI and User Input through the same API

BasePerson currently (as of 2nd June 2020) features:
1. Easily editable movement speeds for sprinting, running, walking and strafing
2. Stamina usage and regeneration
3. Smooth interpolation when rotating
4. Movement along floor plane (so that the player won't run off of slopes or slide off the floor when going downhill)
5. Controllable height first jump and controllable thrust second jump (called jetpack)
6. Support for multiple hands which can hold equipment
More features are to be added

The real power of BasePerson comes when utilized with multiple other nodes for character creation
One such node is PivotPoint, which allows for head rotation FPS style, while also rotating the body if the head rotates too far
Besides that is the SqueezedCollider which dynamically fits itself between the feet and the head so that hitboxes always fit animations
Lastly is the ChickenChain, an alternative to SkeletonIK

**Dependancies**
