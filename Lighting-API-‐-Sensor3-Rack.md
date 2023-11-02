You can send HTTP requests to the Sensor 3 dimmer racks

## Nov 1st Fixes and New Endpoints
### 1\. Endpoint: `/lights/houseOn`

#### `src/routes/lights/houseOn.js`

This endpoint sets the house lights to their maximum brightness.

javascriptCopy code

`/**
 * POST request handler to turn on the house lights.
 * @param {Request} request - The incoming HTTP request.
 * @returns {Response} A JSON response indicating success or failure.
 */
export async function POST() {
  try {
    await lxApi.setLightLevel('72', 100); // 72 is the channel for house lights
    return json({ success: true });
  } catch (error) {
    console.error('Server error:', error);
    return json({ error: 'Internal Server Error' }, { status: 500 });
  }
}`

### 2\. Endpoint: `/lights/houseOff`

#### `src/routes/lights/houseOff.js`

This endpoint sets the house lights to their minimum brightness.

javascriptCopy code

`/**
 * POST request handler to turn off the house lights.
 * @param {Request} request - The incoming HTTP request.
 * @returns {Response} A JSON response indicating success or failure.
 */
export async function POST() {
  try {
    await lxApi.setLightLevel('72', 0); // 72 is the channel for house lights
    return json({ success: true });
  } catch (error) {
    console.error('Server error:', error);
    return json({ error: 'Internal Server Error' }, { status: 500 });
  }
}`

### 3\. Endpoint: `/lights/releaseAll`

#### `src/routes/lights/releaseAll.js`

This endpoint releases all the lights in the system.

javascriptCopy code

`/**
 * POST request handler to release all lights.
 * @param {Request} request - The incoming HTTP request.
 * @returns {Response} A JSON response indicating success or failure.
 */
export async function POST() {
  try {
    await lxApi.releaseAllLights();
    return json({ success: true });
  } catch (error) {
    console.error('Server error:', error);
    return json({ error: 'Internal Server Error' }, { status: 500 });
  }
}`

### 4\. LX API Functions

#### `src/lib/lx/lxApi.js`

javascriptCopy code

`/**
 * Set light level for a specific channel or a list of channels.
 * @param {string | string[]} channels - A single channel UDN or an array of channel UDNs.
 * @param {number} level - The light level to set.
 * @returns {Promise<void>} A promise that resolves when the command has been sent.
 */
export const setLightLevel = async (channels, level) => {
  // Implementation details
};

/**
 * Release all lights in the system.
 * @returns {Promise<void>} A promise that resolves when the command has been sent.
 */
export const releaseAllLights = async () => {
  const xmlCommand = `<release_all space="1"/>`;
  return rateLimitedSendCommand(xmlCommand);
};`

These endpoints and functions provide basic control over the house lights in your system, allowing you to turn them on, turn them off, and release them. Ensure to test them in your application to verify that they work as expected.