# xmip-core-transport-azure-event-grid

Azure Event Grid transport: a topic, and subscriptions that deliver what is published to it, to a webhook among other places. One event is one Stream, its id kept beside it. A Send Location publishes a Stream as one wire event to a topic endpoint with the topic key; a Receive Location is the webhook a subscription delivers to: it answers the validation handshake Event Grid opens with, then takes each event as a Stream. A topic endpoint is a Location. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

The endpoint, the target parser, HTTP itself and the judgment of an answer come from [xmip-core-transport-http](https://github.com/xmip-io/xmip-core-transport-http) (ADR-0044); this technology takes nothing of [xmip-core-transport-azure](https://github.com/xmip-io/xmip-core-transport-azure).

## The wire event is the event capability's

The event a Stream travels in is [xmip-core-event](https://github.com/xmip-io/xmip-core-event)'s `wire::WireEvent`, the Event wire form, version 1.0, that Event Grid and Xmip both follow: its attributes, its JSON format, `data_base64` for bytes, written and read there once (ADR-0065 clause 3), and a published event's identity is minted by xmip-core's one generator. What stays here is Event Grid's (`envelope`): the `se.xmip.stream` type a Stream is published under, the one-mebibyte ceiling an event keeps and the share of it the envelope takes (`ceiling`), and a Stream's bytes out of an event another publisher wrote. A Stream travels as `data_base64`, so nothing is refused for its content.

## Sending and receiving

A Send Location publishes one `POST` per Stream to its topic endpoint, `https://<topic>.<region>-1.eventgrid.azure.net/api/events`, or to the topic endpoint URL a target names. Requests go on connections kept between them (`http::endpoint::Connections`, offering HTTP/1.1). A publish carries no deduplication key, so a send is at least once.

A Receive Location keeps its listener at its `listen` address, bound as its transport is opened (`Configured::listening`), and the connections Event Grid keeps open on it (`http::inbound::Inbound`): each receive takes the next request from whichever connection posts first, one event or a batch. Before it delivers anything Event Grid proves the webhook willing, and the webhook answers at once: an `OPTIONS` naming its origin in `WebHook-Request-Origin` for a wire event subscription, a `SubscriptionValidation` event's code echoed as `validationResponse` for an Event Grid schema one (`webhook`). A request that is not a delivery is answered at once, its caller turned away, and the receive goes on for the others (ADR-0018, amendment 2026-11-13). The origin URI is the event's source, the topic endpoint it was published to, with the event id as its fragment. A topic is not claimed.

## Acknowledgement

Event Grid waits on its connection for the answer to a delivery until the runtime's whole receive cycle has ended for every event in it (runtime-model section 5; `batch::status`):

- **Every event accepted**: `200`.
- **Any failed**: `503`, and Event Grid delivers the whole batch again by its retry policy. The runtime publishes a batch in one write or not at all (`Arrived::batched`), so no event of it was published and each is new when it returns.
- **Otherwise, any refused**: `401` (a sender not identified) or `400`, the statuses Event Grid does not retry for a webhook (its `403` and `422` it would), so the batch is not delivered again: its accepted events are Xmip's and its refused ones refused for good.

No round trip is added: the answer is the one Event Grid always waited for, only later. A node that dies after its Ledger has the events and before it answers is delivered the batch again. The event's `source` and `id` are its publisher's choice, which Event Grid does not check, so they are no record of what was received (`Arrived::with_record`). Until 2026-12-25 they were, and a second event under a pair already seen was accepted and lost.

## Security

- **The wire.** A send goes over Xmip's TLS (Transport Layer Security), [xmip-core-library-tls](https://github.com/xmip-io/xmip-core-library-tls), where the topic endpoint is `https://`, through the http technology's, which the `tls` feature turns on and the service links; an `http://` endpoint, a stand-in's, is in the clear. A receive listens in the clear (`EventGridTransport::bind`, `transport::socket::bind_tcp`), whatever the feature.
- **What it presents.** A Send Location presents the topic key in the `aeg-sas-key` header with each publish (`Configured::FRAMES`, `Key`; `client::KEY_HEADER`): a key carried in a header, naming nobody beside it, an API key and not an access key that signs. The key is the Location's own `secret`, a `password` secret, or a Party's `api-key` identity (ADR-0019 clause 3), presented by [xmip-core-authenticate-api-key](https://github.com/xmip-io/xmip-core-authenticate-api-key), which the service links wherever it links Event Grid (ADR-0019, amendment 2026-12-05), as `transport::presenting::said_in` reads it, told whether TLS protects the connection. It is read at each publish, so a key set again reaches the next publish without a restart (ADR-0019, amendment 2026-10-29; ADR-0015, amendment 2026-11-25). A Receive Location is the webhook Event Grid connects to, and presents nothing.
- **The far end** (`Session`) expects one topic key, compared in constant time, and answers another `401 Unauthorized`.
- **Not spoken yet.** An HTTPS webhook: Event Grid delivers only to one, so no subscription of Azure's reaches a Receive Location that listens in the clear ([webhook event handlers](https://learn.microsoft.com/azure/event-grid/handler-webhooks); open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme, `azure-event-grid`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration).

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `listen` | receive | required | the host and port deliveries are listened for at |
| `timeout` | both | optional | how long an endpoint that stops answering is waited on |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
