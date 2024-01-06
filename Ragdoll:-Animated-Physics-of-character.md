# Ragdoll: Animated Physics of Character

## Key Definitions

**Ragdoll** - A type of character animation that uses physics simulation to create realistic movement and collisions. Ragdolls allow characters to move and react in a life-like, floppy way after being hit or falling over. 

**Rigidbody** - A Unity component that allows a GameObject to be affected by physics forces like gravity. Rigidbodies are essential for creating ragdolls as they enable physics simulation.

**Joint** - A connection between two Rigidbodies that limits their movement relative to each other. Common joint types used in ragdolls include Hinge, Slider and Fixed. Joints are what "stitch together" the pieces of a ragdoll character.

**Animation** - The process of generating realistic motion for a character over time. Ragdoll animation blends between procedural physics-based motion and traditional animation clips to create a seamless transition.

**Kinematic** - A type of rigidbody that is not affected by physics and is directly controlled by animation or code. Kinematic rigidbodies are useful for driving ragdoll movement in a controlled manner. 

**Blend Tree** - A type of animation controller that allows blending between multiple animation states based on a single input value. Blend trees are commonly used to blend ragdoll physics with normal animation states.

**Trigger** - An event that can be used to signal a change in an object's state. Triggers are useful for initiating ragdoll physics when a character dies or falls over.

## Example Usage

### 1: Creating a Ragdoll Character

1. Create a new empty GameObject to serve as the parent for the ragdoll parts. 

2. Add child GameObjects for the body parts (torso, head, arms, legs etc) and position them appropriately. 

3. Add Rigidbody components to all parts and configure their mass properties. 

4. Add FixedJoint or HingeJoint components between connected parts to form the skeleton. 

5. Add a Collider (usually a MeshCollider) to control collisions. 

6. Create a script that toggles the rigidbodies to kinematic on start for normal animation, then sets them to dynamic on trigger to activate ragdoll.

### 2: Blending Ragdoll with Animation 

```csharp
// Script to blend ragdoll with animation
public Animator anim;
public bool isRagdoll;

void Update() {
  if(isRagdoll) {
    // Blend weight to ragdoll physics
    anim.SetFloat("Blend", 1); 
  }
  else {
    // Blend weight to animation 
    anim.SetFloat("Blend", 0);
  }
}
```

## Extended Learning Topics
- [Ragdools](https://www.youtube.com/watch?v=6t6cTC_B1yw&list=PL8C4SmiVZY0wUFQrUXKQCS3BhRk2MIs8v&index=12)
> Time: 20 minutes
- [Total physics control character](https://www.youtube.com/watch?v=4pX7Cpu5XhQ&list=PL8C4SmiVZY0wUFQrUXKQCS3BhRk2MIs8v&index=13)
> Time: 1 hour
- [Free Animation asset storage + importing](https://www.youtube.com/watch?v=-FhvQDqmgmU&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO&index=1)
> Time: 10 minutes
- [Animation + Animator explanation](https://www.youtube.com/watch?v=vApG8aYD5aI&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO&index=2)
> Time: 15 minutes
- [Animator state switching](https://www.youtube.com/watch?v=FF6kezDQZ7s&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO&index=3)
> Time: 30 minutes
- [Blending trees (one dimensional)](https://www.youtube.com/watch?v=m8rGyoStfgQ&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO&index=4)
> Time: 20 minutes
- [Blending trees (two dimensional)](https://www.youtube.com/watch?v=_J8RPIaO2Lc&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO&index=5)
> Time: 40 minutes
- [Animation Layers](https://www.youtube.com/watch?v=W0eRZGS6dhQ&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO&index=7)
> Time: 40 minutes
