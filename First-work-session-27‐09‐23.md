
### The things to do
* Initial commit
* Dataset access **yusuf**
* Pre-processing?
  * ROI
  * Color Spaces (with brown)
  * Super Pixel
  * We can work in this for making a better result in the Machine Learning
* Feature Extraction
  * Create code for the feature matrix creation
  * code for feature specific extraction
    * function type: 
       * input: image
       * output: 3*N feature extraction
    * Features that can be extract
       * Color
          * Color Clustering
          * Per RGB channel analysis
       * Texture
       * Shape (most important)
       * Features we can try
          * GLCM
             * angles 0, 45, 90, 135
             * distance 1 and 3 ? 
             * Energy, Homogeneity, Inverse, Probability, Energy, Entropy, Contrast, Correlation
          * LBP
          * Geometrical
             * Topological
             * Geometric
             * Structural Descriptors?
         * SIFT

* Machine Learning
    * Function to compare different methods of evaluation with ROC curve
    * looks for best values

### Tasks

Literature Review and potential code development
 
|                       Task                          	|          ETA         	| Owner     	|
|:---------------------------------------------------:	|----------------------	|-----------	|
|  Literature review of Shape Descriptors               |           03-09       |    Edwing   	|
|  Literature review of Color Descriptors               |           03-09       |    Yusuf   	|
|  Literature review of Texture Descriptors             |           03-09       |    Yusuf   	|
|  Literature review of SIFT Descriptors                |           03-09       |    Edwing   	|

