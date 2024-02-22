Components that are involved in the WebRTC

## Signaling

To establish a connection between peers, WebRTC needs clients to exchange metadata to coordinate with them using Signalling. It allows us to communicate over firewalls or work with [NATs](https://en.wikipedia.org/wiki/Network_address_translation) (Network Address Translators) . Technology, that is majorly used for signaling is [WebSocket](https://en.wikipedia.org/wiki/WebSocket), which allows bidirectional communication between peers and signaling servers.

## SDP

[SDP](https://en.wikipedia.org/wiki/Session_Description_Protocol) stands for Session Description Protocol. It describes session information like

* sessionId
* session expiration time
* Audio/Video Encoding/Formats/Encryption etc...
* Audio/Video IP and Port

Suppose there are two peers Client A and Client B that will be connected over WebRTC. Then Client A generates and sends an SDP offer (session-related information like codecs it supports) to Client B then Client B responds with SDP Answer (Accept or Reject SDP Offer). SDP is used here for negotiation between two peers.