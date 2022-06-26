In the process of re-factoring in issue #20, a pre-defined sample terrain was generated for testing. This sample terrain was verified to be correct (for how the program worked at the time).

The sample terrain is a tiny hexagon-shaped island.

The sample terrain's gamma image (that is, the image that defines its shoreline) was generated in the `createTestImage()` function in testcodegenerator.py. It was drawn in code using the PIL library and saved as a file.