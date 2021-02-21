## Controller (Shared Request Library)
A library of methods that simplify access to backend APIs by structuring the headers, data, and parameters of the build and parsing results 
### Access
To reach the shared library, go to src/controller/requests. There are two files of interest here: instrument_requests.js and model_requests.js and instrument_request.js. In each case, statically call the method you're interested in by accessing the static class in the file. 

Ex: InstrumentRequests.get_instruments(params)
### Handling

Errors:

If the method you're interested in has a block that throws a UserError or ServerError under certain circumstances, surround your call with a try catch, and for the catch block, then perform e.message to retrieve the error from it, finding some way to display this in the UI.

Successful Calls:

Returns of each call will be JSON objects equivalent to the ones documented in Januario's API. In the instances of APIs which return a JSON object with a "results" field (namely requests to get multiple instruments or models), the returned object will be the contents of the "results" field. 
