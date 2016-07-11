Welcome to the DTI_FreeWater_GradientDescent wiki!

The C++ code is based on the DTI methodology from the paper "Free water elimination and mapping from diffusion MRI" by Pasternak O1, Sochen N, Gur Y, Intrator N, Assaf Y. I, Tomas Kojar, take full responsibility for any mistakes.

The Required external libraries are Eigen. It was used for its least-squares algorithm in initializing an initial guess for the embedding map X.

The theoretical background can be found in: "From High Energy Physics to Low Level Vision" by N. Sochen, R. Kimmel, and R. Malladi . 

I included in the main folder some of the tensors computations eg. Christoffel Symbols in the pdf titled "Some Tensors and theirs Derivatives used in the Gradient Descent"


The DTIdataset3.csv and bvectDTI30.csv are sample brain datasets.

Even though the code is very slow as of now, I uploaded it in hope that others can help to improve its speeds and correctness.

If you have any questions you can email me at tomas.kojar@mail.utoronto.ca.

Best wishes,
Tomas