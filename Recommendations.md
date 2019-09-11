## Development context
The 3D implementation must be close to the Matterport implementation. It must keep the quality of comments in the 3D extension (tensor shapes, brief description understandable, ...)

## Development priorities 
Our **high priority** is to get a 3D implementation as quicly as possible without all possibilities offered by Matterport Implementation. So in this first part, we will not consider:
* USE_MINI_MASK=True
* USE_RPN_ROIS=False (used to debug with external ROIs)
* random_rois != 0,  especially in `data_generator` (random rois are used to debug)