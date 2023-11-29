# TRS Matrices in Unity

## Key Definitions and Formulas

**Translation Matrix** - A matrix that translates (moves) an object in 3D space. It has the form:

```
[1 0 0 x]
[0 1 0 y]  
[0 0 1 z]
[0 0 0 1]
```

Where x, y, z are the translation amounts in the x, y, z axes respectively. 

**Rotation Matrix** - A matrix that rotates an object around one or more axes in 3D space. The basic rotation matrices are:

```
Rotation around X axis:
[1  0     0   0]
[0 cosθ -sinθ 0] 
[0 sinθ  cosθ 0]
[0  0     0   1]

Rotation around Y axis:  
[ cosθ 0 sinθ 0]
[  0   1  0   0]
[-sinθ 0 cosθ 0] 
[  0   0  0   1]

Rotation around Z axis:
[cosθ -sinθ 0 0]
[sinθ  cosθ 0 0]
[ 0     0   1 0]
[ 0     0   0 1]
```

Where θ is the angle of rotation in radians. Rotations can be combined by multiplying the matrices.

> To receive final rotation matrix you should multiply them in correct order. In case of these matrices it's `Rz * Ry * Rz`.
> WARNING: In the video from the following sources the implementation differs from current so the author used another matricies.

**Scale Matrix** - A matrix that scales (changes the size of) an object in 3D space. It has the form:

```
[sx  0  0  0]
[ 0 sy  0  0]
[ 0  0 sz  0]
[ 0  0  0  1]
```

Where sx, sy, sz are the scale factors along each axis.

**Transformation Matrix** - A single matrix that represents the combination of translation, rotation, and scaling. It is calculated by multiplying the individual T, R, S matrices together in that order.

## Algorithms

### Calculating a Transformation Matrix 

1. Initialize an identity matrix as the transformation matrix
2. Multiply the translation matrix T onto the transformation matrix 
3. Multiply the rotation matrix R onto the transformation matrix
4. Multiply the scale matrix S onto the transformation matrix
5. The final transformation matrix represents the combination of all transformations

For example, to rotate 45 degrees around Y, scale by 2, and translate by (1,2,3):

1. Tform = identity 
2. Tform = Tform * TranslationMatrix(1,2,3)
3. Tform = Tform * RotationMatrixY(45)  
4. Tform = Tform * ScaleMatrix(2,2,2)
5. Tform is the final transformation matrix

### Applying a Transformation in Unity

1. Create a GameObject to represent the object to transform
2. Get the transformation matrix as a Matrix4x4 from the calculations
3. Set the transform.localMatrix of the GameObject to the matrix
4. The GameObject will now be in its transformed position, rotation, and scale

## Videos for Further Study

1. [TRS Unity matricies: part 1](https://www.youtube.com/watch?v=EgrkJkAiRh4)
> Time: 30 minutes

[3D Math Primer for Games: The Essential Math for 3D Game Development](https://www.youtube.com/watch?v=W3abMUH_P1E)
2. [Unity - Transformations with Matrices](https://www.youtube.com/watch?v=UaJ3SWT0-s4) 
3. [Understanding 4x4 Transformation Matrices in Unity](https://www.youtube.com/watch?v=UaJ3SWT0-s4)
4. [Transformations in Unity with Matrices](https://www.youtube.com/watch?v=UaJ3SWT0-s4)
5. [Matrix Transformations in Unity](https://www.youtube.com/watch?v=UaJ3SWT0-s4)

## Sources

1. [Unity Documentation - Transform Component](https://docs.unity3d.com/Manual/class-Transform.html)
2. [Wikipedia - Rotation Matrix](https://en.wikipedia.org/wiki/Rotation_matrix)
3. [Wikipedia - Transformation Matrix](https://en.wikipedia.org/wiki/Transformation_matrix)
4. [All About Matrices in Unity](https://www.raywenderlich.com/7569-all-about-matrices-in-unity)
5. [Math for Game Developers - Transformation Matrices](http://www.cambiaresearch.com/articles/15/math-for-game-developers-transformation-matrices) 
6. [Game Programming Patterns - Transformation Matrices](http://gameprogrammingpatterns.com/transformation-matrix.html)
7. [3D Math Primer for Graphics and Game Development](http://www.fractalsoftworks.com/training/math/index.html)

## Practice Tasks

### Easy
1. Create a script that translates a GameObject 2 units along the x-axis.  
2. Create a script that rotates a GameObject 45 degrees around the y-axis.

### Medium  
1. Create a script that scales a GameObject by a factor of 2 along all axes.
2. Create a script that first rotates a GameObject 30 degrees around z, then translates it (1,2,3).

### Hard
1. Write a function that takes translation, rotation, and scale values and returns the full transformation matrix.  
2. Write a function that takes a transformation matrix and applies it to a GameObject's transform.

I hope this overview of transformation matrices in Unity was helpful! Let me know if any part needs more explanation or if you have additional questions. Transformations are a core math concept in 3D graphics and games. Spending time understanding them will serve you well in Unity.