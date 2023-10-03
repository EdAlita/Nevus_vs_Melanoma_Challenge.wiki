### TODO:  We will review and list successful methods used in the literature.

** An Identification Method of Feature Interpretation for Melanoma Using Machine Learning **

    - ISIC Database
    - Preprocessing: 
          - noise removed, sharpened and filtered images. 
          - Use of Treshholding, K-Means with 2 clusters and create mask to crop leassion.
    - Texture Features
         - GLCM: Contrast, Similarity, Homogeneity, Energy, Correlation and Angular Second Matrix.
         -  four direction angles (0°, 45°, 90°, and 135°) and three gray levels (8, 16, and 32)
     - Color Features
         - 3 moment measure? Formula in the paper seems interesting.
     - Shape Features
         - Measurements over area and perimeter over the crop images.
         - Use the above measurement to calculate Dispersity, Saturation and Roundness. 
    - Feature Selection using REF Ranking?
### Reference:

[1]: [An Identification Method of Feature Interpretation for Melanoma Using Machine Learning](https://www.mdpi.com/2076-3417/13/18/10076)

