# Unity Game Development Course: Rigidbody Casts and Overlaps

In this lesson, we will explore the Rigidbody casts and overlaps available in Unity's Physics system. We will discuss the different types of casts and overlaps, explain their use cases, and provide examples of their implementation using Unity's tools.

## 1. Key Definitions and Formulas

### 1.1 Raycast
- A `Raycast` is a line segment that starts at a specific point and goes in a specific direction.
- It is used to detect objects along its path, typically used for line-of-sight checks, shooting mechanics, etc.
- Formula: `Physics.Raycast(origin, direction, distance, layerMask)`

### 1.2 Linecast
- A `Linecast` is similar to a Raycast, but it checks every point along the line segment.
- It is used to detect objects in a straight line between two points, typically used for obstacle avoidance, pathfinding, etc.
- Formula: `Physics.Linecast(start, end, layerMask)`

### 1.3 Spherecast
- A `Spherecast` is similar to a Raycast, but it uses a sphere instead of a line segment.
- It is used to detect objects within a sphere-shaped volume, typically used for character controller collision detection, physics-based interactions, etc.
- Formula: `Physics.SphereCast(origin, radius, direction, out hitInfo, maxDistance, layerMask)`

### 1.4 OverlapSphere
- An `OverlapSphere` detects all colliders within a sphere-shaped volume.
- It is used to find nearby objects or to check if a specific point is overlapped by any colliders, typically used for area-of-effect abilities, trigger zone checks, etc.
- Formula: `Physics.OverlapSphere(center, radius, layerMask)`

### Examples:
1. Raycast Example:
```csharp
RaycastHit hit;
if (Physics.Raycast(transform.position, transform.forward, out hit)) 
{
    // Do something with the hit object
    Debug.Log("Hit object: " + hit.collider.gameObject.name);
}
```
2. Linecast Example:
```csharp
RaycastHit hit;
if (Physics.Linecast(startPoint, endPoint, out hit)) 
{
    // Do something with the hit object
    Debug.Log("Hit object: " + hit.collider.gameObject.name);
}
```

## 2. Algorithms (if used)

This section is skipped as Unity already provides built-in implementations for the discussed casts and overlaps.

## 3. Internet Resources for Further Learning

### Links:

- Unity Documentation: Physics (Methods) - [Link](https://docs.unity3d.com/ScriptReference/Physics.html)

### Videos:

- Unity Physics: (Raycasts) - [Link](https://www.youtube.com/watch?v=jNvmp4SZj9c&list=PL8C4SmiVZY0wUFQrUXKQCS3BhRk2MIs8v&index=10)

> Time: 40 minutes

- Unity: Raycast/BoxCast/SphereCast - [Link](https://www.youtube.com/watch?v=CoTK39SZft8)

> Time: 20 minutes


## 4. Practical Skill Improvement Tasks

### Easy:
1. Implement a Raycast that detects when the player is looking at an interactable object. Display a message on the screen when the Raycast hits the object.
2. Create a Spherecast that, when triggered by a player's action, pushes nearby objects away from the sphere. 

### Medium:
1. Use a Linecast to find the shortest path between two points in a maze-like environment, avoiding obstacles along the way.
2. Implement an OverlapSphere to create an explosion effect that damages all enemies within a certain radius. 

### Difficult:
1. Combine a Raycast, Linecast, and Spherecast to create a guided missile system that detects enemies within a cone-shaped field of view, follows them using a Linecast, and explodes upon proximity using a Spherecast.
2. Create a complex gameplay mechanic using multiple OverlapSpheres to simulate an AI enemy's perception and trigger different states based on the presence of nearby players or objects.

Note: The difficulty levels are subjective and can be adjusted based on the skill level of the students.