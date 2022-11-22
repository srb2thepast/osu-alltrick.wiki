# Intro to Skill Dev - Math

<aside>
🚧 This page is a heavy work in progress.

</aside>

# Desmos

Desmos is the most useful website you can have to do any math with. You can easily copy paste all any math snippets from the documentation into it and it works instantly. All graphs from the osu!at wiki use it in documentation as well.  

# Curves

The curves are literally the building blocks of every skill’s calculators. Take Slider Aim’s acc factor, for example:

It all starts out with combo scaling. 

$$
f_{curve}\left(x\right)=\frac{1}{\left(x\cdot6\right)+1}
$$

$x$ = number of 50s in the map

$$
h_{curve}\left(x\right)=\frac{1}{x+1}
$$

$x$ = number of 100s in the map

$$
A_{ccFactor}=\left(\frac{c}{n}\cdot h_{curve}\left(h\right)\cdot f_{curve}\left(f\right)\right)
$$

- Where
    
    $c$ = current combo
    
    $n$ = amount of circles in the map (combo scaling)
    

[https://www.notion.so/o-at-Slider-Aim-4dc3141e5b3c401f82483e244ed99c67#de937cc4c5d9404c80f9c1161a9e365c](../o!at%20-%20Strain%20Skills%20ca5cbb88d8d1445783e0ffaf1c384175/o!at%20-%20Slider%20Aim%208805a402f5fd418d8e464f6627e82032.md)