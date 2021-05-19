## The Model
The model is a compiled package written in C++, and used as an addon to the project. The addon can be found under "./detector-addon/build/Release/cppaddon.node"

The detectors in the package are SimpleAnomalyDetector and HybridAnomalyDetector, both inherits from TimeSeriesAnomalyDetector.

The interface that connects the javascript code and the C++ code called Detector and is written in index.h and index.cpp files.

The Interface has 2 main functions:
1) LearnNormal - The function gets a path to a csv model and a string of detector type ("hybrid" or "regression"), and learns the given model by the detector type. The function returns a string in csv format of correlated features found in the model (also called - ModelFile).
2) Detect - The function gets a ModelFile and a path to csv data, and detects anomalies found in the file, by the given trained model.
The function returns a string in csv format of anomalies found in the data.

## Detector class
The detector class is written in javascript and has only one simple function called calculate. The function gets a path to model file, path to anomaly file and detector type, and calls the functions in the addon in the proper order. The function also returns the anomalies found in the anomaly file.
## For Developers
### Modules
The modules used in this project in order to create the addon are: node-gyp and napi-addon-api
To install them, simply write "npm install package-name"
### Adding Detectors
In order to add custom detector or modify existing detectors, you can add to the code written in index.cpp your own type of detectors to accept, and also create you own detector that inherits from TimeSeriesAnomalyDetector.