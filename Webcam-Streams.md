# Incoming Webcam Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/webcam-streams-in.png)

## Messages

### video-stream added

```
a["{
\"msg\":\"added\",
\"collection\":\"video-streams\",
\"id\":\"someRandomString\",
\"fields\":{\"deviceId\":\"xxx\",\"meetingId\":\"<MEETING_ID>\",\"userId\":\"xxx\",\"stream\":\"<STREAM_ID>\",\"name\":\"Bob\"}
}"]
```

### start

```
{
"id":"start",
"type":"video",
"cameraId":"<STREAM_ID>",
"role":"viewer",
"sdpOffer":"",
"meetingId":"<MEETING_ID>",
"voiceBridge":"12345",
"userId":"xxx",
"userName":"Alice",
"bitrate":200,
"record":true
}
```

### startResponse

### playStart

# Outgoing Webcam Streams

## Overview

## Messages