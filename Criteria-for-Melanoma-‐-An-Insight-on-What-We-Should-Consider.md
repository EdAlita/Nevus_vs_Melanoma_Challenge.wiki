## What is Nevus? 

First things first, "Pigmented skin lesions (often referred to as PSLs), also known as moles or nevi (nevus in singular), are the normal part of the skin, although they are closely related to malignant melanoma" [1]. That means we try to separate benign (nevus) from malignant (melanoma). 

## Criteria and potential descriptors to detect. 

Let's examine the criteria for diagnosing a malignant PSL and corresponding descriptors.

ABCD criteria (CI) | ABCD rule of dermoscopy (DI) | Descriptor (CI) | Descriptor  (DI)
-- | -- | -- | --
(A) Asymmetry: the overall shape of the lesion | (A) Asymmetry: contour, colors, and structures | Shape Descriptors (moments) | Measure to asymmetry, homogeneity.
(B) Border irregularity: ill-defined and irregular borders | (B) Border sharpness: abrupt cut-off of pigment pattern | Gradient + Entropy | Boundary thickness 
(C) Color variegation: colors are non-uniform | (C) Color variegation: presence of 6 defined colors | Histogram per channel | New color space in 6 dim*
(D) Diameter: ≥6 mm | (D) Differential structures: the presence of 5 differential structures | Shape Descriptors (radius) | - 


Glasgow 7-point checklist (CI)	| 7-point checklist (DI) | Descriptor (CI) | Descriptor (CI)
-- | -- | -- | --
(1) Changes in size	| (1) Atypical pigment network | Area | - 
(2) Changes in shape		| (2) Blue-whitish veil | Uniformity | Color measure 
(3) Changes in color		| (3) Atypical vascular pattern | Color uniformity | - 
(4) Diameter ≥7 mm		| (4) Irregular streaks | Shape Descriptors (radius) | ?
(5) Inflammation		| (5) Irregular dots/globules | - | Connected components
(6) Crusting or bleeding		| (6) Irregular blotches | - | ?
(7) Sensory change		|  (7) Regression structures | - | - 

*Six possible colors of a lesion on the RGB color space.
Color | Red | Green | Blue
-- | -- | -- | --
White | 1 | 1 | 1
Red  | 0.8 | 0.2 | 0.2
Light brown | 0.6 | 0.4|  0
Dark brown | 0.2 | 0 | 0
Blue-gray | 0.2 | 0.6|  0.6
Black | 0 |0 | 0 

### References 

[1]: [_Computerized analysis of pigmented skin lesions: A review_](https://www.sciencedirect.com/science/article/pii/S0933365712001108#tblfn0015)