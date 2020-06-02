BasePerson is a framework for developing moving characters which can be controlled by AI and User Input through the same API


BasePerson currently (as of 2nd June 2020) features:

1. Easily editable movement speeds for sprinting, running, walking and strafing
2. Stamina usage and regeneration
3. Smooth interpolation when rotating
4. Movement along floor plane (so that the player won't run off of slopes or slide off the floor when going downhill)
5. Controllable height first jump and controllable thrust second jump (called jetpack)
6. Support for multiple hands which can hold equipment
7. Support for user input, including jump buffering
8. Coyote Time (an additional period of time after falling in which a character can still jump)

More features are to be added


The real power of BasePerson comes when utilized with multiple other nodes for character creation  
One such node is PivotPoint, which allows for head rotation FPS style, while also rotating the body if the head rotates too far  
Besides that is the SqueezedCollider which dynamically fits itself between the feet and the head so that hitboxes always fit animations  
Lastly is the ChickenChain, an alternative to SkeletonIK



***
_This node extends KinematicBody_


### Non essential Dependencies

A descendant of the BasePerson should be named Head. This node will not be rotated when BasePerson turns to a target. This node will also be rotated when user input is given, or when fully_face_target is called

A descendant of that Head node can also have a camera node called Camera. This node must also extend MoveableNode so that if "change_perspective" is pressed in user input, the camera will move around


### Essential Dependencies

The root node of the scene that BasePerson is in has to extend Director

### Signals

**shoot**()  
    Emitted in shoot_guns, equipped nodes which act like guns can use this to know when to shoot


**died**(code: int)  
    Emitted if BasePerson gets killed in any way. The code sent corresponds to the Killcodes enum


**aim**(target: Vector3)  
    Emitted in aim_guns(position: Vector3), equipped nodes can use this to aim at the same position


**jumped**()  
    Emitted when the first jump is initiated. Mainly used in the Animator Script to play a jump animation


### Setter Signals

These signals are emitted in setter functions

**health_updated**(health)

**max_health_updated**(max_health)

**stamina_updated**(stamina)

**max_stamina_updated**(max_stamina)

The above signals are mainly used by the HUD. They emit the new values for the corresponding resources


### Enumerations

**Killcodes**

    KILLED = 0  
        Signifies when this node was killed in an expected way (eg. by a gun)

    SUICIDE = 1  
        Signifies when this node was killed by this node in any way

    GLITCHED = 2  
        Signifies when this node was killed in an unexpected way (eg. fell out of the map)


The following is specifically used in move_to_vector  
These signify which speed the Person should move at, as set in walk_speed, run_speed, sprint_speed

**Speeds**

    WALK = 0  
    RUN = 1  
    SPRINT = 2  

### Exported Variables

***sprint_speed*** = 10.0

***run_speed*** = 5.0

***walk_speed*** = 2.5

***strafe_speed*** = 3.0


***max_health*** = 100.0 **setget** set_max_health

***max_stamina*** = 3.0 **setget** set_max_stamina