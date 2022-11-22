# o!at - Cursor Control

### Table of Contents

# Definition

Cursor Control is the ability to aim consistently and controlled. Some examples of patterns that test this are:

- Protoflicker’s diff spike (consistent mix of squares and streams)
- Circle placement that does not match linearly with tap spacing
- Angles that are extremely difficult to transition into.
- Breaking the expected flow of a map.

It’s important to remember in what way Cursor Control and Flow Aim are two different skills.

Flow Aim’s focus is more on **Streams**, **Lines**, ****and **Circles**, while Cursor Control’s focus is more ****************************Geometry****************************, ****************************Required Snapping****************************, and 

# Map Examples

- Protoflicker

![Graph in theory, where X = circle and Y = strain function where larger jumps create an increases](Untitled.png)

Graph in theory, where X = circle and Y = strain function where larger jumps create an increases

# Calculations

## Base Equations:

$Standard \ Deviation: \sqrt{\frac{1}{N}\left(\sum_{i=1}^{N}\left(L\left[i\right]-a_{vg}\right)^{2}\right)}$

- Standard Deviation is useful for when you want to see how large the data given deviates from it’s average.
- Personal Notes
    
    So... how do you find out what makes a skill in a map hard?
    
    Well, here’s a good way to start:
    
    Since this is an aim skill, lets start by thinking of with all the properties involved when aiming from circle to circle:
    
    - Likely hood to overshoot
    - Differences in angle
        - Variation in angles
        - Deviation from a $180\degree$angle. (the farther from 180 the angle is, the less of a straight line the cursor will follow to get to that circle.)
    - Position differences
    
    Now, lets look at some timing properties that may have an impact on aim difficulty:
    
    - Note Islands
    
    In the focused pattern in [this map:](o!at%20-%20Cursor%20Control%20a1ca33ec3a164a8fb2536e695eae9252.md)
    
    - 4 circles appear in a straight line
        - The distance of each of those circles is ___.
        - The pre-angles of c1,c2, and c3 = $180\degree$ , with an overall 180 UR of $0\degree$.
    - Another 4 circles appear.
        - For the first circle:
            - The distance of that circle to the previous is ___.
            - The pre-angle of that circle (c4) is $60\degree$. The 180 UR has thus now become $60\degree$.
        - For the second circle:
            - The distance from that circle to the previous is ___.
            - The pre-angle of that circle (c5) is also $60\degree$. 180 UR is now $75.89\degree$.
        - For the rest:
            - The distance from each circle of them to their previous is ___.
            - The pre-angle of them are $180\degree$.  The 180 UR is now $75.89\degree$.
    - And the pattern repeats.
    
    If this cycle were to repeat forever, the Angle UR would stay at about $75.89\degree$.
    
    Two changes in the cursor’s velocity occur (c4 and c5). 
    

As the difficulty of aiming a circle increases linearly, we might just be able to multiply the Angle UR by that number.

So far, the calculation looks like this:

$$
\sqrt{\frac{1}{a_{count}}\left(\sum_{i=1}^{a_{count}}\left(c_{a}\left[i\right]-180\right)^{2}\right)} \cdot avg_{dist}
$$

Variables:

1. [(Based off of the Standard Deviation)](o!at%20-%20Cursor%20Control%20a1ca33ec3a164a8fb2536e695eae9252.md)
    1. $a_{count} = \text{length}(c_a)$,
    2.  $c_a = \text{List of HitObject.Angle}$ 
    3. $a_{vg} = 180$ ($\pi$ in code because hitobj.angle is in radians)
2. Other
    1. $c_{dist} = \text{List of HitObject.Distance}$
    2. $a_{vgdist} = \text{mean}(c_{dist})$

# Pull requests