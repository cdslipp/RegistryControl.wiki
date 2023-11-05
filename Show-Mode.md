# Show Mode Toggle Documentation

## Overview

The show mode toggle feature allows users to switch between different modes of display within the application. This feature is backed by a PocketBase service which stores the current state of the show mode. The state is synchronized in real-time across all clients through the use of PocketBase's real-time subscription capabilities.

## Implementation

The `showMode` feature is implemented as a Svelte writable store, which can be imported and used in Svelte components to reactively update the UI based on the current mode.

### Importing the Store

The `showMode` store can be imported from the main stores file in your Svelte project:

```javascript
import { showMode } from '$lib/stores';
```

### Subscribing to Changes

When your application is loaded in the browser, it automatically subscribes to changes to the `show_mode` record in the PocketBase backend:

```javascript

`subscribeToShowModeChanges();`
```

This ensures that any updates to the show mode status are received in real-time and the UI can be updated accordingly.

### Toggling the Show Mode

To toggle the show mode, you can call the `toggleShowMode` function, which performs the following actions:

1.  It reads the current value of the `showMode` store.
2.  It calculates the new value by negating the current value.
3.  It sends an asynchronous request to update the PocketBase record.
4.  Upon success, it updates the `showMode` store with the new value.

### Example Usage in a Svelte Component

To use the show mode toggle in a Svelte component:

```svelte

<script>
  import { showMode, toggleShowMode } from '$lib/stores';

  async function handleToggle() {
    await toggleShowMode();
  }
</script>

<button on:click={handleToggle}>
  Toggle Show Mode
</button>

{#if $showMode}
  <div>Show mode is ON</div>
{:else}
  <div>Show mode is OFF</div>
{/if}
```

In this example, clicking the button will toggle the show mode and the UI will reactively display the current state.

### Unsubscribing from Changes

If you need to unsubscribe from the real-time updates (for example, when unmounting a component), you can call the `unsubscribeFromShowModeChanges` function:

```javascript

unsubscribeFromShowModeChanges();
```

This will prevent any further updates to the `showMode` store from being received from the backend.

Conclusion
----------

The show mode toggle is a reactive feature that allows for real-time synchronization of display modes across all client instances of the application. With the provided functions, integrating this feature into Svelte components is straightforward and allows for a dynamic and responsive user experience.
