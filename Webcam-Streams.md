# Incoming Webcam Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/webcam-streams-in.png)

## Messages

### video-stream added

```json
a["{
\"msg\":\"added\",
\"collection\":\"video-streams\",
\"id\":\"someRandomString\",
\"fields\":{\"deviceId\":\"xxx\",\"meetingId\":\"<MEETING_ID>\",\"userId\":\"xxx\",\"stream\":\"<STREAM_ID>\",\"name\":\"Bob\"}
}"]
```

### start

```json
{
"id":"start",
"type":"video",
"cameraId":"<STREAM_ID>",
"role":"viewer",
"sdpOffer":"SDP offer string",
"meetingId":"<MEETING_ID>",
"voiceBridge":"12345",
"userId":"xxx",
"userName":"Alice",
"bitrate":200,
"record":true
}
```

### startResponse

```json
{
"connectionId":123,
"type":"video",
"role":"viewer",
"id":"startResponse",
"cameraId":"<STREAM_ID>",
"sdpAnswer":"SDP answer string"
}
```

### playStart

```json
{
"connectionId":123,
"type":"video",
"role":"viewer",
"id":"playStart",
"cameraId":"<STREAM_ID>"
}
```

# Outgoing Webcam Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/webcam-streams-out.png)

## Messages

### start

```json
{
"id":"start",
"type":"video",
"cameraId":"<STREAM_ID>",
"role":"share",
"sdpOffer":"SDP offer string",
"meetingId":"<MEETING_ID>",
"voiceBridge":"12345",
"userId":"xxx",
"userName":"Alice",
"bitrate":200,
"record":true
}
```

### startResponse

```json
{
"connectionId":123,
"type":"video",
"role":"share",
"id":"startResponse",
"cameraId":"<STREAM_ID>",
"sdpAnswer":"SDP answer string"
}
```

### playStart

```json
{
"connectionId":123,
"type":"video",
"role":"share",
"id":"playStart",
"cameraId":"<STREAM_ID>"
}
```

### userShareWebcam

```json
["{
\"msg\":\"method\",
\"method\":\"userShareWebcam\",
\"params\":[\"<STREAM_ID>\"],
\"id\":\"someRandomId\"
}"]
```