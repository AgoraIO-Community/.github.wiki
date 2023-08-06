## Overview

This wiki provides instructions on how to integrate [ActiveFence](https://www.activefence.com/video-content-moderation/) with the [Agora Video SDK](https://docs.agora.io/en/) to enable video content moderation capabilities. 

ActiveFence uses AI to detect potential policy violations in live video streams, such as nudity, violence, weapons, etc. It can generate real-time flags when such content is detected, which can then be consumed by custom server to take appropriate actions, such as cutting the stream or banning the user.

We have provided sample code in the following repositories demonstrating how to integrate ActiveFence with Agora Video SDK:

- [AgoraIO-Community/Agora-ActiveFence-iOS](https://github.com/AgoraIO-Community/Agora-ActiveFence-iOS)
- [AgoraIO-Community/Agora-ActiveFence-Android](https://github.com/AgoraIO-Community/Agora-ActiveFence-Android)

## Prerequisites

To follow along with the sample apps, you will need:

- An Agora developer account and API credentials
- An ActiveFence API key

## Integrating ActiveFence

The key steps to integrate ActiveFence moderation with Agora are:

1. Sign up for ActiveFence and get your API key.
2. After joining a channel with RtcEngine, enable the content inspector.
3. Optionally on the ActiveFence dashboard, add your server to the webhooks.
  1. Use the connectionChangedTo callback to know when the local user has been kicked.

See the sample repos linked above for exact implementation details.

### Optional Kicking Server

We also provide an optional kicking server that can be deployed to automatically kick users from Agora channels when policy violations are detected.

The kicking server repo with one-click deploy is here:

- [AgoraIO-Community/agora-activefence-kicker](https://github.com/AgoraIO-Community/agora-activefence-kicker)

## Conclusion

With just a few lines of code, you can integrate powerful video moderation into your Agora-powered application using ActiveFence. This enables you to keep your video streams safe and appropriate for your audience.

Check out the sample projects to see it in action, and let us know if you have any other questions!