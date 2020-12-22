# Main Websocket communication

Most business objects are send and received over a single web socket connection to the so called "main websocket".

## Connection

You'll be able to connect to the websocket by opening a new websocket to `wss://<BBB_WEB_APP_HOST>/html5client/sockjs/<RANDOM_DIGITS_3>/<RANDOM_ALPHANUMERIC_8>/websocket` where `<BBB_WEB_APP_HOST>` is the host under which the BBB web app is running, `<RANDOM_DIGITS_3>` are three random digits and `<RANDOM_ALPHANUMERIC_8>` is a random string of alphanumeric characters of length 8.



