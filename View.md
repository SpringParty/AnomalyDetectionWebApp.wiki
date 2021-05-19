## The Main Page
The website consists only a main page for anomaly detection.

The page has:
1) An algorithmList dropdown menu
2) 2 UploadButtons for anomaly file and model file
3) A Detect button to run the detection algorithm
4) An AnomalyTable presenting the anomalies found by the algoirthm

## The Flow
1) The user chooses an algorithm from the algorithms list to train his model by
2) The user uploads a csv file for his model data
3) The user uploads a csv file for his anomaly data
4) The user presses the Detect button to run the detection algorithm
5) A table presenting the anomalies found by the algorithm, will display on the screen
* Note - If one of stages 1-3 is not done before stage 4, A notification will pop to the screen, notifying the user of the missing stage
* If the user repeats one of stages 1-3 and then presses the detect button again, the table will update the results, and an update notification will pop to the screen