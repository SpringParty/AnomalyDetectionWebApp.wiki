## General
All components were based on React using with Material-UI and Material-Kit packages.

Material-UI website: https://material-ui.com/

Material-Kit website: https://demos.creative-tim.com/material-kit-react/#/

## Custom Components
In addition, we wrote our own custom components based on components from these packages.
* **AlgorithmsList** - This component is a dropdown list of our built-in algorithms, allowing the user to select one.
* **AnomalyTable** - This component is a table of all anomalies found after the detection. The table holds the following data:
   1) The feature found with anomaly
   2) The anomaly starting time
   3) The anomaly ending time
   4) The reason for this anomaly
* **DetectButton** - This button sends a POST request to the server to perform the detection algorithm with the provided by the user
* **Notification** - A notification snackbar that informs the user about certain warnings, errors or events occurring in the website
* **UploadButton** - This button allows the user to upload files to the website. The component consists a button that opens the user's file-explorer, and a textbox showing the name of the chosen file 