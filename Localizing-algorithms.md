1. In image classification, an image is passed through several layers of a CNN
2. The final layer of CNN outputs the probabilistic value, belonging to each class
3. We will extend this to localize objects

### Localizing objects using sliding windows
1. Using sliding window, we generate lot of croped image.
2. Next, predict object of the cropped window
3. The prediction of images in the cropped window can be done with pre-trained features
### Problems
* Find objects with same size as the window. sliding window will miss an object if the object size is larger than the window. Solved using Scale Space
* Missing objects due to moving of window.
* Lot of computation, so we can use convolutaion in this cases

### Scale-space concept
* Concept of using images that are of various sizes
* Image reduced to smaller sizes, hense bigger images can be stii detected by same window
* Resizeing causes image imperfections, so use image smoothing

R-CNN
Fast R- CNN
Faster R CNN
Single shot multi-box detector

https://arxiv.org/pdf/1312.6229.pdf
