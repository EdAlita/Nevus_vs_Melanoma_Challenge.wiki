We follow [1]for several reasons:

- Combines a couple of techniques as an outcome of a comparison of methodology. 
- One of the highest scores for hair-removal application datasets (includes a ground truth).
- Comprehensive and easy to implement.
- In addition to transforming into the grayscale, one can look up at the color channels separately (further analysis though). 

The steps are as follows.

1. Transform to grayscale. 

2. Rough detection of hairs. 
 
     a) Match-filtering with the (first) derivative of Gaussian (MF-DOG) [2]. The formula is given as follows. ![resim](https://github.com/EdAlita/Nevus_vs_Melanoma_Challenge/assets/45808617/e643805b-6af1-4aa2-9846-466b8e5ca6e5)

     b) Self-adaptive thresholding for initial rough detection.

3. Morphological phase for refining.

     a) Closing with a square-shaped SE with a radius of 3 to fill the gaps. This process is repeated until no more change is observed.

     b) CC-Labeling algorithm with restriction of circularity, namely, Haralick circularity condition [3]. Followed by morphological area opening function is used to filter out small objects, which are smaller than 130 pixels. The value of this condition is empirically determined on this dataset. 

4. Superimposing (simply overlaying) the detected hairs.

5. Fast marching inpainting technique following [4] (practically hard to implement, so we will implement TELEA) .


> [1] Abbas Q, Garcia IF, Emre Celebi M, Ahmad W. A feature-preserving hair removal algorithm for dermoscopy images. Skin Res Technol. 2013 Feb;19(1):e27-36. doi: 10.1111/j.1600-0846.2011.00603.x. Epub 2011 Dec 28. PMID: 22211360.

> [2] S. Chaudhuri, S. Chatterjee, N. Katz, M. Nelson, and M. Goldbaum, "Detection of blood vessels in retinal images using two-dimensional matched filters," in IEEE Transactions on Medical Imaging, vol. 8, no. 3, pp. 263-269, Sept. 1989, doi: 10.1109/42.34715

> [3] Haralick, Robert. (1974). A Measure for Circularity of Digital Figures. Systems, Man and Cybernetics, IEEE Transactions on. SMC-4. 394 - 396. 10.1109/TSMC.1974.5408463. 

> [4] Bornemann, Folkmar & März, Tom. (2007). Fast Image Inpainting Based on Coherence Transport. Journal of Mathematical Imaging and Vision. 28. 259-278. 10.1007/s10851-007-0017-6. 