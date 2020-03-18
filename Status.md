Welcome to the SFND_2D_Feature_Tracking wiki!

ToDo notes

18/03/2020:
- Harris Corner Detector NMS implementation bug. The process allows for potential overlap between keypoints.
- KNN implementation segmentation fault. Could not find the error. Update: Seems like it has to do with the cross_check parameter in the BF matcher type. When selecting cross check (true) then knn call fails. Otherwise it does run. However, the filter removes all matches???
