Overview
--------

The Power over Ethernet (PoE) Status API is a SvelteKit endpoint designed to interact with a TP-Link network switch to retrieve the status of PoE on its ports. The API is part of a theatre control system for The Registry Theatre in Kitchener, Ontario. It plays a crucial role in remotely managing the power status of cameras connected to the switch, aiding in the seamless operation of theatre functionalities.

API Endpoint: `GET /video/cameraStatus`
---------------------------------------

This endpoint is responsible for fetching the current PoE statuses of all the ports on the TP-Link switch.

### Process Flow:

1.  Login to Switch: First, the system attempts to log in to the TP-Link switch's web interface using the `loginToSwitch` function. This is necessary because the switch requires authentication to access its control panel and settings.

2.  Fetch PoE Status: Upon successful login, a GET request is made to the switch's PoE configuration page (`PoeConfigRpm.htm`). The response from this request is HTML content that includes a JavaScript object defining the PoE status for each port.

3.  Parse Response: The system parses the HTML response to extract the JavaScript object containing the PoE statuses. This is done using a regular expression to match the specific pattern in which the data is stored.

4.  Return Status: Finally, the PoE statuses are returned as a JSON response, making it accessible for the front-end or any other system component that needs this information.

### Response Format:

The API responds with a JSON object that includes the PoE status for each port on the switch.

Example:

jsonCopy code

`{
  "poeStates": [1, 0, 1, 0, 1, 0, 1, 0]
}`

In this example, ports 1, 3, 5, and 7 have PoE enabled (`1`), while ports 2, 4, 6, and 8 have PoE disabled (`0`).

Backend Function: `loginToSwitch`
---------------------------------

Located in `lib/video/switchApi.js`, this asynchronous function is responsible for logging into the TP-Link switch's web interface. It uses credentials stored in environment variables `TPLINK_USERNAME` and `TPLINK_PASSWORD`.

### Environment Variables:

-   `TPLINK_USERNAME`: The username for logging into the TP-Link switch.
-   `TPLINK_PASSWORD`: The password for logging into the TP-Link switch.

### Functionality:

The function constructs a form-encoded body with the login credentials and sends a POST request to the switch's login endpoint (`logon.cgi`). It then checks the response to ensure that the login was successful.

### Error Handling:

If the login attempt fails, the function throws an error and logs the issue to the console. This is crucial for debugging and ensuring the reliability of the system.

### Potential Enhancements and Security Considerations:

-   The login function currently does not handle sessions or cookies, which might be required if the TP-Link switch implements session-based authentication.
-   Storing credentials in environment variables is a common practice, but ensure that the `.env` file containing these variables is secure and not exposed to unauthorized parties.

Conclusion and Future Steps
---------------------------

The PoE Status API provides a crucial interface for managing and monitoring the power status of devices connected to the TP-Link switch. However, during development, it was observed that the switch's web interface stopped responding after implementing the login functionality. This could be a security measure by TP-Link to prevent automated login attempts, and further investigation and potential coordination with TP-Link's support might be necessary to resolve this issue and ensure reliable operation.