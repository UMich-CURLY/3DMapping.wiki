## MotionSC
- ### [STPN.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/STPN.py)
     * Backbone of MotionSC, a slightly modified spatio-temporal pyramid network from (2).
- ### [MotionSC.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/MotionSC.py)
     * MotionSC model. The backbone is a STPN (2), and the head is a semantic segmentation head (3). 

## LMSCNet
- ### [LMSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/LMSCNet_SS.py)
     * LMSCNet model, implementation from (3).
     * Single stage version, as it has better performance at full resolution. 

## SSCNet
- ### [SSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/SSCNet.py)
     * SSCNet (6) model, with implementation from (3).
- ### [SSCNet_full.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/SSCNet_full.py)
     * SSCNet (6) full model, with implementation from (3). Deconvolution is added to the output to create a finer resolution prediction.