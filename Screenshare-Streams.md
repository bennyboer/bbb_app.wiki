# Incoming Screenshare Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/screenshare-streams-in.png)

## Messages

### screenshare added

```json
a["{
  \"msg\":\"added\",
  \"collection\":\"screenshare\",
  \"id\":\"someRandomString\",
  \"fields\":{
    \"meetingId\":\"<MEETING_ID>\",
    \"screenshare\":{
      \"voiceConf\":\"12345\",
      \"screenshareConf\":\"67890\",
      \"stream\":\"someString\",
      \"vidWidth\":2176,
      \"vidHeight\":1224,
      \"timestamp\":\"1608641957232\"
    }
  }
}"]
```

### start

```json
{
  "id":"start",
  "type":"screenshare",
  "role":"recv",
  "internalMeetingId":"<MEETING_ID>",
  "voiceBridge":"12345",
  "callerName":"<INTERNAL_USER_ID>",
  "sdpOffer":"SDP offer string",
  "userName":"Bob"
}
```

### startResponse

```json
{
  "connectionId":123,
  "type":"screenshare",
  "role":"recv",
  "id":"startResponse",
  "response":"accepted",
  "sdpAnswer":"SDP answer string"
}
```

# Outgoing Screenshare Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/screenshare-streams-out.png)

## Messages

### start

```json
{
  "id":"start",
  "type":"screenshare",
  "role":"send",
  "internalMeetingId":"<MEETING_ID>",
  "voiceBridge":"12345",
  "callerName":"<INTERNAL_USER_ID>",
  "sdpOffer":"SDP offer string",
  "vh":1235,
  "vw":2195,
  "userName":"Alice"
}
```

### startResponse

```json
{
  "connectionId":123,
  "type":"screenshare",
  "role":"send",
  "id":"startResponse",
  "response":"accepted",
  "sdpAnswer":"SDP answer string"
}
```