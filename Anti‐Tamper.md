Anti-Tamper is a feature that enables you to monitor some of the clients that connect to the share.
This is especially useful for situations where you have a central display that some guests could potentially mess with.
When Anti-Tamper is enabled, you will be informed when users mess with that display in any way.

It is also combined directly with the fancy-by-default version of the remote screen.

## Usage
To use Anti-Tamper on a given client, the following conditions need to be fulfilled:
- When creating the share, Anti-Tamper had to be enabled (i.e. the switch labeled "Use Anti-Tamper" had to be turned on)
- The client needs to be connected to the `/fancy/<share name>` (i.e. the URL displayed under the line saying "fancy-by-default view") endpoint
- You need to enable Anti-Tamper when prompted or via the settings panel in the top left corner.

These settings will be persisted in the browsers across reloads.

Ideally, for each client, you define a "Client Name", which is sent to your display when tampering is detected.
This allows you to uniquely identify the client that was tampered with. This however is optional.


## What it changes compared to the normal mode
If you do not enable Anti-Tamper on any client, then nothing changes and for all clients where it is not enabled, nothing changes either.
The only difference a user can see is that when connecting to the "fancy-by-default view", a popup appears asking them whether or not they want to enable Anti-Tamper.

For clients using Anti-Tamper, the following operations will trigger a notification on your screen:
- Opening the settings panel
- Leaving the browser (or tab)
- Closing the browser
- Reloading the page
