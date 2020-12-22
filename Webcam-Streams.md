# Incoming Webcam Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/webcam-streams-in.png)

## Messages

### video-stream added

```json
a["{
  \"msg\":\"added\",
  \"collection\":\"video-streams\",
  \"id\":\"<ID>\",
  \"fields\":{
    \"deviceId\":\"<DEVICE_ID>\",
    \"meetingId\":\"<MEETING_ID>\",
    \"userId\":\"<INTERNAL_USER_ID>\",
    \"stream\":\"<STREAM_ID>\",
    \"name\":\"<USERNAME>\"
  }
}"]
```

### start

```json
{
  "id":"start",
  "type":"video",
  "cameraId":"<STREAM_ID>",
  "role":"viewer",
  "sdpOffer":"<SDP_OFFER>",
  "meetingId":"<MEETING_ID>",
  "voiceBridge":"<VOICE_BRIDGE>",
  "userId":"<INTERNAL_USER_ID>",
  "userName":"<USERNAME>",
  "bitrate":200,
  "record":true
}
```

### startResponse

```json
{
  "connectionId":<CONNECTION_ID>,
  "type":"video",
  "role":"viewer",
  "id":"startResponse",
  "cameraId":"<STREAM_ID>",
  "sdpAnswer":"<SDP_ANSWER>"
}
```

### playStart

```json
{
  "connectionId":<CONNECTION_ID>,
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
  "sdpOffer":"<SDP_OFFER>",
  "meetingId":"<MEETING_ID>",
  "voiceBridge":"<VOICE_BRIDGE>",
  "userId":"<INTERNAL_USER_ID>",
  "userName":"<USERNAME>",
  "bitrate":200,
  "record":true
}
```

### startResponse

```json
{
  "connectionId":<CONNECTION_ID>,
  "type":"video",
  "role":"share",
  "id":"startResponse",
  "cameraId":"<STREAM_ID>",
  "sdpAnswer":"<SDP_ANSWER>"
}
```

### playStart

```json
{
  "connectionId":<CONNECTION_ID>,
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
  \"id\":\"<ID>\"
}"]
```