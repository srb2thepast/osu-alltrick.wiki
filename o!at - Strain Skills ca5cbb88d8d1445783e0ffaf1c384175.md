# o!at - Strain Skills

# Skills Inheriting:

[o!at - Slider Aim](o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/o!at%20-%20Slider%20Aim%208805a402f5fd418d8e464f6627e82032.md)

[o!at - Cursor Control](o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/o!at%20-%20Cursor%20Control%20a1ca33ec3a164a8fb2536e695eae9252.md)

[o!at - Flow Aim](o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/o!at%20-%20Flow%20Aim%20bd30af33bb694e36998a9111e5ae9baf.md)

[o!at - Tapping Efficiency](o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/o!at%20-%20Tapping%20Efficiency%202cf8b2df96ff4e3785fbb51c61461cad.md)

# Features

**Strain Skills are skills whose CurTotalPP value decays every second.**

By setting TotalStrainPP instead of CurTotalPP in your code, the value of the CurTotalPP will smoothly decrease every second, approaching 0.

![Mostly what GetAppliedStrain() looks like. Each time there’s an increase, it means that TotalStrainPP was increased by a number.](o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/Untitled.png)

Mostly what GetAppliedStrain() looks like. Each time there’s an increase, it means that TotalStrainPP was increased by a number.

- GetAppliedStrain(hitobject current,double value)
    - Returns TotalStrainPP with the current point of decay applied to it.
    - Usual use: CurTotalPP = GetAppliedStrain(curHit, TotalStrainPP)

# Calculation

$$
v_{alue}\left(1-d_{ecay}\right)^{t}
$$

- Code Version
    
    ```csharp
    value / Math.Pow((1 / (1-DecayFactor)), obj.StartTime/1000);
    ```
    

![Where value = 100, decay = 0.01, and  t = x](o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/Untitled%201.png)

Where value = 100, decay = 0.01, and  t = x

Where:

- $v_{alue}$ = current TotalStrainPP
- $d_{ecay}$ = The speed at which the value decays by per second.
- $t$ = Total time passed in map
    - Note: Current implementation of $t$ does not account for breaks, so maps with breaks are penalized pretty unfairly right now.