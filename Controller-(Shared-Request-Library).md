A library of methods that simplify access to backend APIs by structuring the headers, data, and parameters of the build and parsing results 
## Access
To reach the shared library, go to src/controller/requests. There are two files of interest here: instrument_requests.js and model_requests.js and instrument_request.js. In each case, statically call the method you're interested in by accessing the static class in the file, headed by "await".

### Example:
await InstrumentRequests.get_instruments(params)
## Handling

### Errors:

Surround your call with a try-catch with a catch block for UserError and ServerError. For these catch blocks, perform e.message to retrieve the error message, then find some way to display this in the UI for your particular case.

### Example:

        try {
            const token = await loginUser({
                username: this.state.username,
                password: this.state.password
            });
            this.setState({error: undefined})
            this.props.setToken(token["auth_token"]);
        } catch (e) {
            let newState = {error: e.message}
            this.setState(newState)
        }

### Successful Calls:

Returns of each call will be JSON objects equivalent to the ones documented in Januario's API. In the instances of APIs which return a JSON object with a "results" field (namely requests to get multiple instruments or models), the returned object will be the contents of the "results" field. 
