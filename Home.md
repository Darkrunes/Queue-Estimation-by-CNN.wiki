Welcome to the Queue-Estimation-by-CNN wiki!
Original YOLO Paper: https://arxiv.org/pdf/1506.02640.pdf

A nice little overview talk: https://www.youtube.com/watch?v=NM6lrxy0bxs

Personal Steps (everyone should do on their own):

1. (optional) Get yo damn github educational package

2. Sign up for aws

3. watch some tutorials on how to upload a keras neural net or anything to an aws server and train it

https://drive.google.com/drive/folders/1Uo5CbOABqnu16mQ9vxXBdEaBOmTHuPRU?usp=sharing
Our Job in steps:
Creating YOLO

Training Dataset: http://host.robots.ox.ac.uk/pascal/VOC/voc2012/VOCtrainval_11-May-2012.tar


1.
Download some datasets we wish to train on that includes humans (yes thats your only constraint use multiple if you wish)

2.
Setup the basic architecture in the paper (can also look at tiny yolo, much smaller)

3.
Figure out how to train the damn thing

Interacting with videos/images
1. Create a program that reads in images/videos (based on arguments)

2. Function that calls the YOLO implementation in another file

3. Function to interpret that correctly

4. Write the number of people in the frame somewhere onto the video frame and output the frame


Break down these steps further as you see fit.
Add more links that will help us.


Someone elses yolo implementation can use as reference: https://github.com/experiencor/keras-yolo2

videos:https://www.youtube.com/watch?v=aUdKzb4LGJI

https://www.youtube.com/watch?v=7nIQv3K_-Qc

this might be useful to see how to read in pascal voc: https://github.com/fizyr/keras-retinanet

Mentor Email: upul.senanayake@unsw.edu.au
