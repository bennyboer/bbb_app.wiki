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

```

### startResponse

```json

```

# Outgoing Screenshare Streams

## Overview

![](https://github.com/bennyboer/bbb_app/wiki/screenshare-streams-out.png)

## Messages

### start

```json

```

### startResponse

```json

```