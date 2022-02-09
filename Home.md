Welcome to the 3DMapping wiki! Here you will find brief descriptions of each file in our repository. Click on a header, then read the notes below each file name. 

To run our software, follow these instructions:

## 1. Generate Raw Data
- Start CARLA: ./CarlaUE4.sh
- Edit parameters in the bottom of [GatherCarlaData.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Data/Generation/GatherCarlaData.py) as desired.
- Run GatherCarlaData.py to begin saving raw data.
- Stop CARLA when enough data has been obtained. 

## 2. Process Data
- Edit parameters in the bottom of [SceneCompletion.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Data/Generation/SceneCompletion.py) as desired, especially where the raw data is located.
- Run SceneCompletion.py to generate processed semantic scenes. 

## 3. Train Model
- Edit the parameters at the top of [Train.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Train.py) with the location of your completed data, and the model you wish to train.
- Run Train.py, and it will train your model while saving the training meta data and weights.

## 4. Test Model
- Edit [Test.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Test.py) with your model location and boolean flags for any tests you wish to perform.
- Run Test.py to obtain your results.
- Run any 