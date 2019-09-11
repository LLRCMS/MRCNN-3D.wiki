## Development context
The 3D implementation must be close to the Matterport implementation. It must keep the quality of comments in the 3D extension (tensor shapes, brief description understandable, ...). The new 3D functions will be added to Python sources with the same name and with the `_3D` name extension. 

## Training DataSet
To test the implementation we will use the `shape` demo of Matterport implementation. We will extent the DataSet with the Z dimension (make pyramidal objects with circle, triangle, rectangle ... i.e. cylinders, prisms, ...). See the `shape3D` directory.

## Development priorities 
Our **high priority** is to get a 3D implementation as quicly as possible without all possibilities offered by Matterport Implementation. So in this first part, we will only consider:
* USE_MINI_MASK=False
* USE_RPN_ROIS=True (when False it is used to debug with external ROIs)
* random_rois = 0,  especially in `data_generator` (random rois are used to debug)
* RPN_ANCHOR_RATIOS: in 3D we will only consider anchor with the symmetry : `b*a*a` for [Z, Y, X] shape ( symmetry along Z) 