# Same area, less trim?

**AP Calculus AB | Optimization | 15 minutes**

A display board has 54 square centimeters of usable space. The first design is 6 cm by 9 cm. Each edge needs a strip of trim. Can you keep the display area and use less trim?

### Investigate

1. Sketch the first board and label each edge. How much trim does it take? Make a different rectangle with the same area. Before calculating, predict which one needs more trim.
2. Let one edge measure $x$ centimeters. Write the other edge and the perimeter in terms of $x$. What values of $x$ make physical sense?
3. The shop can cut any positive real length. Find the dimensions that use the least trim. Use a derivative to justify that your design beats **every** other rectangle of this area. How much trim does it save compared with the first board?
4. The shop changes its rule: both edges must now measure whole centimeters. Does rounding the continuous answer work? List the possible pairs without counting rotations twice, and choose the best design.

### Check your reasoning

1. The original board needs $2(6+9)=30$ cm. A 3 cm by 18 cm board covers the same area but needs 42 cm.
2. The other side is $54/x$, so $P(x)=2x+108/x$ for $x>0$.
3. $P'(x)=2-108/x^2$. It is negative for $0<x<\sqrt{54}$ and positive for $x>\sqrt{54}$. The perimeter therefore reaches its absolute minimum at $x=\sqrt{54}$. Both sides are $3\sqrt{6}$ cm. The saving is $30-12\sqrt{6}$ cm, about 0.61 cm.
4. The factor pairs are $(1,54)$, $(2,27)$, $(3,18)$ and $(6,9)$. Their perimeters are 110, 58, 42 and 30 cm. Rounding both sides of the square to 7 cm gives only 49 square centimeters. Under the whole-centimeter rule, the original board wins.

**For the teacher.** Pause after question 3 and ask students to vote on whether their answer changes under the shop's new rule. A student who proposes 7 by 8 can check the area before comparing perimeters.

**Source for the opening rectangle.** We are the Korean team behind ModuMath. Our [worked algebra warm-up](https://math.hjinlabs.com/?lang=en&utm_source=pinebluff_calc&utm_medium=community&utm_campaign=us_math#/?section=learning) shows how a 54-square-centimeter area and a 3 cm side difference give the 6-by-9 design. Students can complete the calculus investigation entirely on this page.
