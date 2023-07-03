### These are some observations made while working on this project. This is **NOT** some form of PipeWire documentation and may be inaccurate.

Note: Discord is used as an example here, but it can be the case that all Electron/Chromium applications behave the same way.

There is no direct connection between applications running on the system and their audio output streams as exposed by PipeWire. Here are some ways to filter and capture applications using just PipeWire.

## [Nodes](https://docs.pipewire.org/group__pw__node.html)
Nodes that are used by applications to output audio will have their `media.class` property set to `Stream/Output/Audio`. PipeWire exposes some properties on Nodes that can be useful for targeting applications, the keys of most of them start with `application.`. If an application is using PulseAudio, these are automatically available most of the time. Otherwise, the application will have to provide them itself. The most useful ones are
- `application.name`
- `appplication.process.binary` - Name of the executable that exposes the Node
- `application.id` - The desktop ID of the application, *not* the process ID. (Rarely available)
- `application.process.id` - The PID of the application. This isn't useful for persistence.  
Most property keys are officially documented [here](https://docs.pipewire.org/group__pw__keys.html).

For example say we want to capture all audio from Discord. If in a voice chat, the Node that outputs the voice chat sound will have its `application.name` property set to `WEBRTC VoiceEngine`, and the Node that outputs application sounds (e.g. notification sounds, mute/unmute feedback sound) will have that set to `Chromium`. However, all of the Nodes will have `application.process.binary` set to `Discord`. So we can capture all of the nodes based on that. Notice that if we want to capture just the voice chat, we can capture all Nodes that have `application.name` set to `WebRTC VoiceEngine`.

As a last resort, the `node.name` property could be used.

## [Clients](https://docs.pipewire.org/group__pw__client.html)
Alternatively, one can choose to capture all Nodes exposed by specific clients. Clients represent applications more directly since a client usually is just a PipeWire instance. For example, Firefox exposes a client and every one of its streams will have its `client.id` property set to that client's ID. Care needs to be taken for applications that spin up a new PipeWire instance for every PipeWire stream though. Again, Discord is an example here, in its case we could capture all of the Nodes of the Clients with `application.process.binary` set to `Discord`. Clients can have the properties mentioned above, and even applications using the PipeWire API will automatically have them set.

## Listing available targets
The problem with Nodes is that they usually exist only when the application is actively outputting sound. Some apps will only create streams when they need to play audio. Therefore, if listing based on Nodes, they won't be in the list if they're not playing any audio. Clients however are available, in most cases, for the entire lifetime of an application. So even when not playing sound, they can be listed since their Client is available in PipeWire. As mentioned before, some applications spin up a new PipeWire instance every time they create a stream, and therefore multiple Clients can belong to the same application. Additionally, not all applications keep their Client around, so even when tracking Clients they may not be listed.

## Additional resources
This [discussion](https://github.com/flatpak/xdg-desktop-portal/issues/957) for adding application audio capture functionality to xdg-desktop-portal.