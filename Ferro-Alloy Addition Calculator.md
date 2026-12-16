# Ferro-alloy addition calculator

**Ferro-alloys** are master alloys of iron with a high share of one or more other elements, such as silicon, manganese, chromium, molybdenum or vanadium. Melt shops add them to liquid steel or cast iron to bring its chemistry to a target grade, and some (FeSi, FeMn, FeTi) also remove oxygen. This tool works out how many kilograms of each to add, and what the melt will weigh afterwards.

- **Why not pure elements?**Ferro-alloys are cheaper to make, melt at lower temperatures and are denser than pure Si or Ti, so they sink and dissolve instead of floating in the slag.
- **Recovery (yield)**Not all of an added element ends up in the metal. Some oxidises into slag or fume, so each element has a recovery %.

*1*

## Define the ferro-alloys

Typical compositions in weight %, with iron as the balance. Change any value to match your supplier's certificate, or add your own alloy. The orange row sets how much of each element is recovered into the melt.

Typical analyses and recoveries vary by supplier, furnace type and practice (induction vs arc, slag condition, when you add). Use your own plant data where you have it.

*2*

## The melt in the furnace

How much metal is in the furnace now, and its analysis from the latest sample.

Melt mass (kg) Load a typical charge

*3*

## What to calculate

Enter the target analysis and pick which ferro-alloy adjusts each element. Leave a target blank to let that element follow.

Load a target grade

Type the mass of each ferro-alloy you plan to add. The result shows the final chemistry and melt mass.

## Result

**0 kg**ferro-alloy to add

**0 kg**final melt mass

### Additions

### Final composition

Show the element balance (step-by-step working)

## The ferro-alloys in this tool

Each one carries a main element into the melt. Most bring small amounts of carbon, silicon or aluminium too, and the calculator counts these side contributions. "HC", "MC" and "LC" mean high, medium and low carbon: choose LC grades when the steel's carbon limit is tight.

## How the calculation works

For one element and one alloy, a mass balance gives the classic addition formula:

W = M₀ (T − C₀) / (a·R − T)

- **W**: mass of ferro-alloy to add (kg)
- **M₀**: melt mass now (kg)
- **C₀**, **T**: present and target content (as fractions, so 0.85% = 0.0085)
- **a**: element content of the alloy (fraction); **R**: recovery (fraction)

The "− T" in the bottom line accounts for the alloy's own mass diluting the melt. Without it you'd under-add.

### Worked example

1000 kg of steel at 0.30% Mn, target 0.85% Mn, using HC FeMn (76% Mn) with 95% recovery:

W = 1000 (0.0085 − 0.0030) / (0.76 × 0.95 − 0.0085) ≈ 7.7 kg

### Several elements at once

Real alloys bring more than one element: HC FeMn adds about 7% carbon, and SiMn adds both silicon and manganese. So the tool writes one balance for each controlled element *e* and solves them together as a linear system:

M₀·C₀ₑ + Σ Wⱼ·aⱼₑ·Rₑ = Tₑ · (M₀ + Σ Wⱼ·yⱼ)

Here **yⱼ** is the share of alloy *j* that actually stays in the melt: the recovered part of every element plus all of its iron. The final melt mass is **M₀ + Σ Wⱼ·yⱼ**, because what is not recovered leaves as slag or fume.

### Assumptions and good practice

- The melt is well mixed and the additions dissolve completely.
- Iron in the alloy is recovered 100%. Elements in the melt don't oxidise further while you add.
- Additions can only raise an element. If the melt is already above target, dilute with low-alloy scrap or pure iron instead.
- Add deoxidisers (FeSi, FeMn, Al) before easily oxidised elements such as Ti, B and V to improve their recovery.
- Always take a sample after additions and trim if needed. This is a calculation, not a guarantee.