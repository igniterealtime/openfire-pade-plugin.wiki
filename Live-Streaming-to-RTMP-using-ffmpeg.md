# Overview

For a very good background on how to stream live from a browser without installing any extra software, [read this blog](https://mux.com/blog/the-state-of-going-live-from-a-browser/)

Pade is using the Video over WebSockets method as explained in the blog. To use it, you would need an RTMP URI to a streaming service and a streaming key for identification and access.

# How to configure in Openfire

<img src=https://user-images.githubusercontent.com/110731/109879066-05789480-7c6d-11eb-8c32-ea4ed5e2254e.png />

If you want to use a stream key for all users, enter the value here. Otherwise you can keep it blank and users will be prompted to provided a value which will be saved on the client for future subsequent use.

After you enable the feature, you would need to restart the pade plugin to activate it. When activated, the plugin will download ffmpeg binary for either windows64 or linux64 O/S platforms. Only these two platforms are currently supported.

You would also need to enable conference recording 

<img src=https://user-images.githubusercontent.com/110731/109880854-55585b00-7c6f-11eb-95a4-cd0d6b0db83d.png />

# How to start streaming from Pade Meetings

First, you have to be a moderator in order to live stream. Click on the "record desktop" icon as shown below

<img src=https://user-images.githubusercontent.com/110731/109881530-5c339d80-7c70-11eb-89e6-20afff806761.png />

Go to the Chrome Tab and select the tab where pade Meetings is running

<img src=https://user-images.githubusercontent.com/110731/109881832-d401c800-7c70-11eb-9555-0be74a2d326b.png width=50% />

Make sure you check the share audio unless you don't want audio and click on Share to start streaming

<img src=https://user-images.githubusercontent.com/110731/109882906-7e2e1f80-7c72-11eb-9495-cb560debb325.png width=50% />

If you are streaming to you-tube, then your stream should show up in You Tube Studio like this