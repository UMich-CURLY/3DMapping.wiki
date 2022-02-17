## MotionSC
- ### [STPN.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/STPN.py)
     * Backbone of MotionSC, a slightly modified spatio-temporal pyramid network from [MotionNet](https://arxiv.org/abs/2003.06754).
- ### [MotionSC.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/MotionSC.py)
     * MotionSC model. The backbone is a STPN, and the head is a semantic segmentation head used in [LMSCNet](https://github.com/cv-rits/LMSCNet). 

## LMSCNet
- ### [LMSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/LMSCNet_SS.py)
     * LMSCNet model, implementation referring to [LMSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/LMSCNet_SS.py).
     * The network we use is a single stage version, as it has better performance at full resolution. 

## SSCNet
- ### [SSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/SSCNet.py)
     * [SSCNet](https://github.com/shurans/sscnet) model, with implementation from [LMSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/LMSCNet_SS.py).
- ### [SSCNet_full.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/SSCNet_full.py)
     * SSCNet full model, with implementation from [LMSCNet.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Models/LMSCNet_SS.py). Deconvolution is added to the output to create a finer resolution prediction.

## JS3C-Net
The JS3C-Net is one of the state-of-the-art algorithms on semantic scene completion. However, due to its complicated dependencies and outdated libraries used, we decide to separate it from this package. We made a forked version of [JS3C-Net](https://github.com/Song-Jingyu/JS3C-Net) for the CarlaSC dataset. You can check the readme of that repository on how to run training and testing.