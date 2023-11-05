## Overview

The Bitfocus Companion server provides a powerful interface for triggering actions on various devices within a production environment. This document outlines how we've integrated the Companion server into the Registry Control Project to enhance theatre operations control.

## How It Works

The integration is accomplished through HTTP API calls to the Companion server, which is set up to listen for commands on the local network. Our application can trigger remote actions such as pressing buttons configured in Companion, which in turn control devices like lights, projectors, and cameras.

## Example Usage

### CompanionButton Component

We've created a `CompanionButton` Svelte component that sends commands to Companion when interacted with. Here's how to use it:

```svelte
<script>
    import CompanionButton from './path/to/CompanionButton.svelte';
</script>

<CompanionButton page={1} button={1} isToggle={true} />

```
This example creates a toggle button that controls a device configured under page 1, button 1 in the Companion server.

### API Interaction

To send a command to press a button on the Companion server:

javascriptCopy code

`import { sendCompanionCommand } from './lib/companion/companion.js';

await sendCompanionCommand(1, 2); // Presses button 2 on page 1`

Future Functionality
--------------------

The current implementation allows for pressing buttons, but future enhancements could include more advanced interactions like adjusting variables or handling feedback from devices, allowing for even greater control within the theatre environment.

* * * * *

For additional information on Bitfocus Companion and its capabilities, visit the [official documentation](https://bitfocus.io/companion).
