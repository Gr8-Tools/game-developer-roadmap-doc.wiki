> 

Interpolation is a mathematical technique used in game development to estimate values between two known points, based on the assumption that the data between those points is smooth and continuous. It is commonly used to create smooth transitions and animations, as well as to calculate values based on limited input data. One of the most commonly used interpolation methods is linear interpolation, also known as lerp. In addition to linear interpolation, inverse lerp and remap are also important concepts used in game development.

## Subtopics and Definitions

1. Linear Interpolation (LERP): a method that calculates a value between two known points based on a linear function. It assumes that the data between the two points forms a straight line. Lerp takes two input values and a weight value between 0 and 1, and returns a value that is linearly interpolated between the two input values. It is expressed as `lerp(a, b, t) = a + (b - a) * t`, where `t` is the weight value.
   
2. Inverse LERP (also known as "normalized linear interpolation"): the opposite of linear interpolation. Instead of calculating a value between two known points, it calculates the weight value needed to achieve a given value between two known points. Inverse lerp takes three input values: the start point, the end point, and the value to be interpolated. It returns the weight value between 0 and 1 that represents the position of the given value between the start and end points.

3. Remap: a technique used to convert a value from one range to another. It is commonly used in game development for mapping input values (such as mouse position, controller input, or audio levels) from one range to another for more convenient or meaningful usage. Remap takes an input value, the input range (minimum and maximum), and the output range (minimum and maximum), and returns the remapped value. It can be expressed as `remap(value, inputMin, inputMax, outputMin, outputMax) = (value - inputMin) * (outputMax - outputMin) / (inputMax - inputMin) + outputMin`.

4. Spherical Linear Interpolation (SLERP): a type of interpolation commonly used for rotations in 3D space. Unlike linear interpolation, which moves along a straight line, slerp ensures a smooth rotation path by moving along the shortest arc on the surface of a sphere. This is particularly useful when interpolating between two orientations, as it maintains a constant angular velocity and avoids undesirable artifacts like gimbal lock.
    - Quaternion Slerp is a commonly used implementation of SLERP in game development. It takes two quaternions as input and returns a new quaternion representing the intermediate rotation between them.

Interpolation techniques, such as linear interpolation, inverse LERP, remap, and SLERP, provide powerful tools for creating smooth animations, transitions, and realistic movements in game development. By understanding these concepts and using them effectively, developers can enhance the visual and interactive experience of their games.

## Additional Materials

### Articles

> [Cheat-sheet](https://thatfrenchgamedev.com/1026/game-programmers-handy-maths-formulas/)

1. [Linear Interpolation](https://www.cuemath.com/linear-interpolation-formula/) - This article describes tasks that can be resolved with this technique, provides examples and explanations.

> 15 minutes

2. [Inverse Lerp & Remap](https://www.ronja-tutorials.com/post/047-invlerp_remap/#inverse-lerp) - Explanation of usage Lerp, InvLerp and Remap functions in shader programming.

> 15 minutes

### Videos

1. [Linear Interpolations: Lerp, InvLerp, Remap](https://www.youtube.com/watch?v=-Ii3MrJFBkQ&list=PLImQaTpSAdsD88wprTConznD1OY1EfK_V): (from 01:33:18 - to 02:33:48): Explain basic concepts of interpolations. mostly **linear** interpolation and how it can be used.

> 2 hours

2. [Lerping Fundamentals](https://www.youtube.com/watch?v=IymDGkzwJts): Explain the difference between `Lerp` and `Slerp` for Quaternions.

> 20 minutes

### Tasks

