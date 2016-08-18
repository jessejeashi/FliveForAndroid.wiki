Welcome to the FliveForAndroid wiki!

# Idea & Solution
Flive is a place to reach your audience at any time, and also a channel to watch live events. You can hardly imagine travelling with a better streaming perspective than this way. It's totally different when it's live without going out. Following the World’s Live Events, you can chat with those guys who are also now watching this live video simultaneously.

We do not simply encourage you to watch live streaming videos. Considering the current interpersonal communication, people increasingly tend to limit themselves to their cellphone screen while paying little attention to chatting with their family members or friends. In the meantime, it seems that some people are less interested in participating outdoor activities, like travelling, doing sports, etc. Thus, this live broadcasting app aims at connecting life, travelling and aerial photography together. Here we are able to offer you a place to make friends with backpackers, to chat with friendly travel lovers and to start planning your next trip with your family members.

Therefore, the purpose we develop our live app is to enhance communication among people. In our app, anyone can initiate a live video and other people can see the video in our apps. What’s more, they can post comments when are watching the live broadcast so that they can interact with the recorder and other audience to share their viewpoints.

In order to realize our functions, we use socket.io to achieve real-time chatroom. 
And we use FFMpeg to realize the function of pushing live video flows to the RTMP server. Android devices don’t support RTMP, so we use a third-party player library, vitamio3.0, to play the video using HLS protocol.

# Technical Details
## The video real-time live chatroom
We record the video frames, and push to the server using the RTMP protocol, and play the video using HLS protocol. Form 1 shows the brief introduction of the two protocols.
And the entire process of the video live streaming includes multiple processes, including: recording, encoding, pushing stream to the RTMP server, server processing, server pushing stream to the player, client decoding, and playing the video. The diagram is shown in figure 3.

## Video capturing and encoding
To achieve this function, we use FFMpeg to transmit video frames to the server.  And we use the cellphone camera as the live video and audio capture terminal, use the RTMP protocol to push live streaming flow to the server. And we use H.264 to encode the video stream, and use AAC2 to encode the audio stream. The diagram of the process is shown in the figure below.

## Real-time chatrooms -- Socket.IO
To achieve real-time interactive chatrooms, we use Socket.IO to realize it. Because it provides an event-oriented API that works across all networks, devices and browsers. It is bidirectional, which means we can send events to the server, but also at any time during the communication the server can send events to us. We can see that Socket.IO is very suitable for multiplayer games or real-time communication. Therefore, we build a Socket.IO Node.JS chat server to realize our goal. Our chatroom has the following features: Sending a message to all users joining to the room. Notifies when each user joins or leaves.