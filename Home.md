Welcome to the 3DMapping wiki! Here you will find brief descriptions of each file in our repository. Click on a header, then read the notes below each file name. To run our software, follow these instructions:

1. Generate Raw Data
- Start CARLA: ./CarlaUE4.sh
- Edit parameters in the bottom of [GatherCarlaData.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Data/Generation/GatherCarlaData.py) as desired.
- Run GatherCarlaData.py to begin saving raw data.
- Stop CARLA when enough data has been obtained. 

2. Process Data
- Edit parameters in the bottom of [SceneCompletion.py](https://github.com/UMich-CURLY/3DMapping/blob/main/Data/Generation/SceneCompletion.py) as desired, especially where the raw data is located.
- Run SceneCompletion.py to generate processed semantic scenes. 