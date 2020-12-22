# Incoming Screenshare Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/screenshare-streams-in.png)

## Messages

### screenshare added

```json
a["{
  \"msg\":\"added\",
  \"collection\":\"screenshare\",
  \"id\":\"<ID>\",
  \"fields\":{
    \"meetingId\":\"<MEETING_ID>\",
    \"screenshare\":{
      \"voiceConf\":\"<VOICE_CONF>\",
      \"screenshareConf\":\"<SCREENSHARE_CONF>\",
      \"stream\":\"<STREAM>\",
      \"vidWidth\":<WIDTH>,
      \"vidHeight\":<HEIGHT>,
      \"timestamp\":\"<TIMESTAMP>\"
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
  "voiceBridge":"<VOICE_BRIDGE>",
  "callerName":"<INTERNAL_USER_ID>",
  "sdpOffer":"<SDP_OFFER>",
  "userName":"<USERNAME>"
}
```

### startResponse

```json
{
  "connectionId":<CONNECTION_ID>,
  "type":"screenshare",
  "role":"recv",
  "id":"startResponse",
  "response":"accepted",
  "sdpAnswer":"<SDP_ANSWER>"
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
  "voiceBridge":"<VOICE_BRIDGE>",
  "callerName":"<INTERNAL_USER_ID>",
  "sdpOffer":"<SDP_OFFER>",
  "vh":<HEIGHT>,
  "vw":<WIDTH>,
  "userName":"<USERNAME>"
}
```

### startResponse

```json
{
  "connectionId":<CONNECTION_ID>,
  "type":"screenshare",
  "role":"send",
  "id":"startResponse",
  "response":"accepted",
  "sdpAnswer":"<SDP_ANSWER>"
}
```