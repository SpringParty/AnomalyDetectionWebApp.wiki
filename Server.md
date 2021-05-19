## Server
The current server is based on integration between node.js + express.js (server-side) and axios.js (client-side).
The server listens to the same port as the client, and handles http requests when submitted from client.

## REST Api
# Get('/')
this request redirecting the user to the main page of the application.

# Get('*')
this request redirecting the user to a 404 page (Page not found).

# Post('/api/detect')
this request handling detect request, and contains the following steps:
1. Validating given model type and both csv files (model file and anomaly file) - if one of the parameters is invalid, status 422 is returned.
2. Uploading both csv files to the server.
3. Executing the requested detection algorithm.
4. Parsing the calculated data from detection algorithm.
5. Deleting uploaded csv files from the server.
6. Sending the parsed data back to the server with status 200.
