---
title: "Metrics and Analytics Delivery for Media over QUIC Transport"
abbrev: "MoQT Analytics"
category: std

docname: draft-marzot-moq-client-analytics-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Media Over QUIC"
keyword:
 - media over quic
 - metrics
 - analytics
 - observability
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/moq/"
  github: "gmarzot/draft-marzot-moq-client-analytics"
  latest: "https://gmarzot.github.io/draft-marzot-moq-client-analytics/draft-marzot-moq-client-analytics.html"

author:
 -
    fullname: Giovanni Marzot
    organization: Oracle
    email: giovanni.marzot@oracle.com
 -
    fullname: Altanai Bisht
    organization: Cisco Systems
    email: albisht@cisco.com

normative:
  MOQT: I-D.ietf-moq-transport
  MSF: I-D.ietf-moq-msf
  JSON: RFC8259
  CDDL: RFC8610
  RFC3550:
  RFC7493:
  RFC9002:
  ISO3166:
    title: "Codes for the representation of names of countries and their subdivisions"
    target: https://www.iso.org/iso-3166-country-codes.html
    author:
      org: International Organization for Standardization
    seriesinfo:
      ISO: "3166"
    date: false

informative:
  LOC: I-D.ietf-moq-loc
  CMSF: I-D.ietf-moq-cmsf
  MOQFEEDBACK: I-D.liu-moq-feedback
  MOQMETRICS: I-D.jennings-moq-metrics
  CMCD-MSF: I-D.wilaw-moq-cmcd-event-timeline
  MOQ-QLOG: I-D.pardue-moq-qlog-moq-events
  SECURE-OBJECTS: I-D.ietf-moq-secure-objects
  RFC9000:
  WEBRTC-STATS:
    title: "Identifiers for WebRTC's Statistics API"
    target: https://www.w3.org/TR/webrtc-stats/
    author:
      org: W3C
    date: false
  CMCD:
    title: "Web Application Video Ecosystem - Common Media Client Data"
    target: https://cta-wave.github.io/Resources/common-media-client-data--cta-5004-b.html
    author:
      org: Consumer Technology Association
    seriesinfo:
      CTA: "5004-B"
    date: 2026-04
  CMSD:
    title: "Web Application Video Ecosystem - Common Media Server Data"
    target: https://github.com/cta-wave/common-media-server-data
    author:
      org: Consumer Technology Association
    seriesinfo:
      CTA: "5006"
    date: false
  UAX15:
    title: "Unicode Normalization Forms"
    target: https://www.unicode.org/reports/tr15/
    author:
      org: Unicode Consortium
    seriesinfo:
      "Unicode Standard Annex": "15"
    date: false
  OPENMETRICS:
    title: "OpenMetrics"
    target: https://github.com/prometheus/OpenMetrics/blob/main/specification/OpenMetrics.md
    author:
      org: Prometheus Authors
    date: false
  OTEL:
    title: "OpenTelemetry Metrics Data Model"
    target: https://opentelemetry.io/docs/specs/otel/metrics/data-model/
    author:
      org: OpenTelemetry Authors
    date: false
  RELAY-ANALYTICS:
    title: "Relay Analytics for Media over QUIC Transport"
    target: https://github.com/gmarzot/draft-marzot-moq-relay-analytics
    author:
      -
        name: Giovanni Marzot
    date: false
  WEBTRANSPORT-API:
    title: "WebTransport"
    target: https://www.w3.org/TR/webtransport/
    author:
      org: W3C
    date: false
  COMPUTE-PRESSURE:
    title: "Compute Pressure Level 1"
    target: https://www.w3.org/TR/compute-pressure/
    author:
      org: W3C
    date: false
  LONGTASKS:
    title: "Long Tasks API"
    target: https://www.w3.org/TR/longtasks-1/
    author:
      org: W3C
    date: false

--- abstract

This document defines a data model for metrics of Media over QUIC Transport
(MoQT) sessions, and their delivery over MoQT. Metric sets describe sessions,
transports, tracks, subscriptions, media pipelines, and playback, as measured by
publishers, subscribers, and relays. A Metric Report carries the metric sets of
one reporter; it is specified in CDDL and has a JSON encoding. Reports are
published on MoQT tracks, as requested by a MOQT Streaming Format (MSF) catalog or
by configuration, to a relay on the session that carries the media or to another
collection point. A Setup Option carries a session identifier with which the
reports of both endpoints of a session can be joined. On a session-level track,
the two endpoints of a session send each other reports about that session, and
the server tells the client where to deliver its reports.

--- middle

# Introduction

MoQT {{MOQT}} is a media-agnostic publish/subscribe protocol running over QUIC
and WebTransport. It exposes protocol events and delivery coordinates, such as
sessions, requests, namespaces, tracks, groups, and objects, that are useful for
operational measurement. A deployment may also have a media pipeline that
exposes codec, frame, buffer, and playback statistics.

Implementations expose these measurements under different names and units, and
aggregate them by different rules: subscription counters in one implementation,
QUIC recovery state in another, and WebRTC statistics {{WEBRTC-STATS}} at a media
endpoint. Without common definitions, the observations of a publisher, a relay,
and a subscriber cannot be compared, and cannot be joined with one another.

MSF {{MSF}} allows a catalog to declare publish tracks on which a subscriber sends
metrics, and defines a packaging for the payload of {{MOQMETRICS}}. That payload
carries one named gauge or counter per object and does not define the meaning of
individual metrics. {{CMCD-MSF}} uses such publish tracks to send the Event Mode
keys of Common Media Client Data {{CMCD}} as MSF event timeline records. This
document defines metrics for MoQT, a report format for them, and how reports are
delivered and joined. It does not depend on either document.

## Overview

This document defines the following:

Metric sets ({{sets}}):
: Typed groups of related metrics, each describing one measured entity such as
  a transport, an inbound track, or a playback session. As with WebRTC
  statistics, every member other than the identifying members is optional, so
  that a reporter includes only what it can measure.

Metric Reports ({{report}}):
: A container that carries a batch of metric sets from one reporter. Its data
  model is specified in CDDL {{CDDL}} independently of any encoding, and this
  document defines a JSON {{JSON}} encoding of it; other encodings can be added
  ({{encodings}}).

Delivery ({{delivery}}):
: A mapping of Metric Reports onto the objects of a MoQT analytics track,
  integration with the MSF and CMSF catalog, reverse-path delivery to and
  aggregation at relays, delivery to other collection points, and redirection
  between them. A session-level track carries reports between the two
  endpoints of a session, and each endpoint's request for the other's reports.

Joining ({{joining}}):
: Means of joining metric sets from subscribers, relays, and publishers that
  describe the same MoQT session.

## Non-Goals

This document does not define how a subscriber plays media, a replacement for QUIC
congestion-control feedback, or per-object delivery feedback such as that defined
in {{MOQFEEDBACK}}. It does not require a reporter to report every metric set or
member. It does not define how metric sets are exported to other monitoring
systems, or the records that implementations keep of their own operation, such as
access logs ({{export}}).


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms defined in {{MOQT}}, including Session, Client,
Server, Track, Track Namespace, Group, Object, Publisher, Subscriber, and Relay.
Client and server are the two roles in a session; publisher and subscriber are
roles for a track. An endpoint can publish some tracks and subscribe to others on
the same session. In addition:

Reporter:
: An endpoint or relay that produces metric sets.

Collector:
: A component that receives, stores, aggregates, or presents metric sets.

Metric Set:
: A typed collection of members describing one measured entity at one point in
  time.

Member:
: A named value within a metric set.

Metric Report:
: A container carrying one or more metric sets from a single reporter.

Analytics Track:
: A MoQT track whose objects carry Metric Reports.

Collection Point:
: A MoQT endpoint that accepts analytics tracks, such as an edge relay, an
  upstream relay, an origin, or a dedicated collector.

Reverse-Path Delivery:
: Delivery of a reporter's analytics track on the same MoQT session that the
  reporter uses for media, so that the first collection point is its edge relay.

Session-Level Analytics Track:
: A session-level track ({{MOQT}}) on which one endpoint of a MoQT session sends
  the other Metric Reports about that session ({{session-track}}).

Report request:
: A request that either endpoint of a MoQT session gives the other on its
  session-level analytics track, saying which Metric Reports it asks for, how
  often, and, from a server, where ({{report-request}}).

Session UID:
: A value that the server of a MoQT session assigns and sends to the client, in
  SETUP ({{session-uid}}) or on its session-level analytics track, which both
  endpoints report so that their metric sets for that session can be joined.

Edge Relay:
: The relay at the other end of the MoQT session of a publisher or subscriber.

Upstream, Downstream:
: Toward the publisher, and toward the subscribers, of the track under
  discussion.

Operator:
: The party that runs a relay.

Requesting Party:
: The party on whose behalf analytics about a delivery are collected, usually the
  service that publishes the content.

Join:
: To relate metric sets that describe the same session, or the same delivery,
  from different reporters.

Aggregate:
: To merge metric sets of the same type from several sources into one metric set
  ({{aggregation}}).

Member and field names in this document use lowerCamelCase, consistent with
{{WEBRTC-STATS}} and the MSF catalog. Metric set type names use lowercase words
separated by hyphens.


# Metric Model {#model}

## Measurement Layers

Members are measured at one of the following layers:

* MoQT layer: requests, subscriptions, objects, groups, and streams;
* QUIC layer: round-trip time, loss, congestion control, flow control, and
  datagrams;
* media layer: encoding, decoding, frames, and codecs;
* playback layer: buffering, latency, stalls, and rendering; and
* environment layer: the device, its network access, and the application.

Each metric set type in {{sets}} belongs to one layer. A reporter MUST NOT
report a value measured at one layer in a member defined at another layer. For
example, a subscriber that has no playback signal cannot report a playback
stall based on transport observations alone.

## Value Types {#types}

Each member has one of the following value types:

Counter:
: A cumulative, non-decreasing value over the lifetime of the metric set. Counts
  are unsigned integers. Cumulative times are numbers in seconds.

Counter map:
: A cumulative count per key, as an array of pairs of a key and its count. Keys are
  unsigned integers or text strings. Each key MUST appear at most once, and the
  pairs MUST be in ascending order of their keys, with text strings ordered by their
  UTF-8 bytes. A key is present only if its count is non-zero. The counts are
  cumulative over the lifetime of the metric set.

Gauge:
: A value sampled at the metric set's timestamp that may increase or decrease.
  A gauge may also report a high-water mark, such as the largest location sent.

Histogram:
: A distribution of observations made over the lifetime of the metric set; see
  {{histograms}}.

Attribute:
: A descriptive value, such as a codec string or a state, that is not a
  measurement.

A reporter SHOULD report the most current value of each member as of the metric
set's `timestamp`.

A gauge is aggregated ({{aggregation}}) by one of the rules `sum`, `mean`, `min`,
`max`, or `none`. The rule is `mean` unless the definition of the gauge states
another.

Durations are expressed in seconds, bitrates in bits per second, and sizes in
bytes. Timestamps are integers in milliseconds since the Unix epoch, consistent
with the MSF catalog. A reporter SHOULD NOT report a value with more precision
than it measures, for example a duration from a 0.1 ms timer to more than four
decimal places of a second.

## Optionality {#optionality}

Every member of a metric set is OPTIONAL, other than `type`, `id`, `timestamp`,
and the members that this document defines as required. A reporter MUST omit a
member that it cannot measure or derive as defined, rather than reporting zero or
a placeholder value. A collector MUST interpret an absent member as "not
reported", not as zero, unless the definition of the member gives its absence a
meaning.

## Lifetime and Resets

A metric set describes an entity, such as a transport or a track, for as long as
that entity exists at the reporter. Counters and histograms accumulate from the
time the reporter first creates the metric set. The `id` of a metric set MUST
remain stable for its lifetime, and a reporter MUST use a new `id` whenever the
counters of a metric set are reset. A reporter that restarts satisfies this by
using a new reporter `id`, in which metric set identifiers can be used again
({{reporter-id}}). A collector can therefore treat a change of `id` as a counter
reset.

## Identifiers and Cardinality {#cardinality}

Metric sets refer to one another by `id`, for example an `inbound-track` set
names its session in `sessionId`. These identifiers are scoped to the reporter
and are not meaningful to other reporters.

The principal operational scope is normally the track. Group and object
identifiers are useful locally, for joining and debugging, but are not
suitable as dimensions of a time series. Reporters SHOULD aggregate group- and
object-level observations into counters or histograms, as the metric sets in
this document do. A `userId` ({{report}}) is likewise not suitable as a
dimension of a time series, and track namespaces and names can have high
cardinality across a deployment.

A collector identifies the publication and the track that a metric set describes
by `namespace` and `trackName` ({{analytics-namespace}}). A reporter MUST include
both in each metric set that describes one track, and `namespace` in a set that
describes a track namespace. A `media-source` or `inbound-media` set instead
names its track by `trackId`. Only an aggregated metric set leaves out those that
differ among its sources ({{aggregation}}).

The `namespace` is the Track Namespace of the track itself. A subscriber reports
it also when the catalog does not state it in the track object, so that the track
inherits it ({{MSF}}).


# Metric Sets {#sets}

Each metric set has the following members:

`type`:
: Attribute, required. The metric set type, as defined in this section or as an
  extension type ({{extensions}}).

`id`:
: Attribute, required. An identifier for the metric set, unique within the
  reporter for the lifetime of the set.

`timestamp`:
: Required. The time at which the members of the set were sampled, in
  milliseconds since the Unix epoch. Rates and durations between two reports of
  a metric set are computed from their `timestamp` values.

`sources`:
: Attribute. Present only in an aggregated metric set, where it gives the number of
  its sources ({{aggregation}}). An absent member means that the set is not
  aggregated.

`observer`:
: Attribute. `self`, or `peer` for a metric set that the reporter received from the
  other endpoint of a session and passes on ({{passing-on}}). An absent member means
  `self`.

`ended`:
: Attribute, boolean. `true` in the last report of a metric set whose entity no longer
  exists at the reporter. An absent member means `false`.

The following metric set types are defined. {{RELAY-ANALYTICS}} defines further
types, with which a relay describes itself.

| Type | Layer | Describes |
|---|---|---|
| `session` | MoQT | A MoQT session |
| `requests` | MoQT | Requests of one kind |
| `transport` | QUIC | The QUIC connection of a session |
| `outbound-track` | MoQT | A track as sent by the reporter |
| `inbound-track` | MoQT | A track as received by the reporter |
| `subscription` | MoQT | One subscription |
| `media-source` | media | An encoder output for a track |
| `inbound-media` | media | A decoder input for a track |
| `playback` | playback | Playback of a set of tracks |
| `environment` | environment | Conditions at the reporter |
{: title="Metric Set Types"}

A reporter describes each track that it publishes on a session in an
`outbound-track` set, and each track that it subscribes to in an `inbound-track`
set. An endpoint that publishes and subscribes on the same session reports sets of
both kinds, and its role in the session is in its `session` set.

## session

`role`:
: Attribute. The reporter's role in the session, `client` or `server` ({{MOQT}}).

`transportId`:
: Attribute. The `id` of the `transport` set for this session.

`version`:
: Attribute. The negotiated MoQT version ({{MOQT}}). A version defined by an
  Internet-Draft is given as `draft-` and the number of that draft, for example
  `draft-18`.

`binding`:
: Attribute. `quic` or `webtransport`.

`state`:
: Attribute. One of `connecting`, `established`, `draining`, or `closed`. The
  state is `draining` once GOAWAY has been sent or received on the session.

`setupTime`:
: Gauge, seconds. Time from the start of the connection to completion of the
  MoQT session setup.

`startedAt`:
: Attribute. The time at which the MoQT session setup completed, in milliseconds
  since the Unix epoch.

`goawayCount`:
: Counter. GOAWAY messages received.

`sessionUid`:
: Attribute. The session UID of the session ({{session-uid}}), as 16 lowercase
  hexadecimal digits.

`peerReporterId`:
: Attribute. The reporter `id` of the peer, when known, for example from an
  analytics track that the peer publishes on this session.

`errorCode`, `reason`:
: Attribute. The error code with which the session was closed ({{MOQT}}), and a
  short reason phrase. Reported only in a set with `ended` set to `true`.

## requests

A `requests` set summarizes the requests of one kind in one direction, on one
session or, when `sessionId` is absent, across all sessions of the reporter.

`kind`:
: Attribute, required. One of `subscribe`, `fetch`, `publish`,
  `publish-namespace`, `subscribe-namespace`, `subscribe-tracks`, `track-status`,
  or a request kind defined by an extension to {{MOQT}}.

`direction`:
: Attribute, required. `outgoing` for requests that the reporter sends, or `incoming`
  for requests that it receives.

`sessionId`:
: Attribute. The `id` of the `session` set.

`count`:
: Counter. Requests sent or received, including those not yet answered.

`succeeded`:
: Counter. Requests answered with a response other than an error.

`failed`:
: Counter. Requests answered with an error, or ended by their receiver without an
  answer.

`cancelled`:
: Counter. Requests that their sender withdrew before they were answered.

`active`:
: Gauge. Requests not counted in `succeeded`, `failed`, or `cancelled`. Aggregated
  with `sum`.

`responseTime`:
: Histogram, seconds. Time from sending a request to receiving its response, or from
  receiving a request to sending its response.

`errorCodes`:
: Counter map, keyed by the REQUEST_ERROR code. Requests that failed with each code.
  The sum of the counts is at most `failed`.

A reporter counts each request in at most one of `succeeded`, `failed`, and
`cancelled`, so that `count` equals their sum plus `active` when all five
members are present. A REQUEST_UPDATE belongs to the request that it modifies
and is not counted as a request. Requests for session-level tracks
({{session-track}}) are counted like any others.

## transport

A `transport` set describes the QUIC connection {{RFC9000}} underlying a
session. The RTT members have the meanings defined in {{RFC9002, Section 5}}.

Loss and congestion are known to the sender of the affected packets. In the
`transport` set of a subscriber, these members describe what the subscriber sends,
such as requests and acknowledgments, and not the media that it receives. For the
media, they are in the `transport` set of the relay or publisher that sends it.

{{webtransport-stats}} lists the members that an application can obtain from the
WebTransport API.

`sessionId`:
: Attribute. The `id` of the `session` set.

`bytesSent`, `bytesReceived`:
: Counter, bytes. UDP payload bytes sent and received.

`packetsSent`, `packetsReceived`:
: Counter. QUIC packets sent and received.

`packetsLost`:
: Counter. QUIC packets declared lost, including those that arrive later.

`latestRtt`, `minRtt`, `smoothedRtt`, `rttVar`:
: Gauge, seconds. The latest_rtt, min_rtt, smoothed_rtt, and rttvar values.
  `minRtt` is aggregated with `min`; the others use `mean`.

`congestionWindow`:
: Gauge, bytes. The congestion window.

`bytesInFlight`:
: Gauge, bytes. Bytes sent but not yet acknowledged or declared lost.

`maxDatagramSize`:
: Gauge, bytes. The max_datagram_size value of {{RFC9002, Appendix B.1}}: the
  largest UDP payload that the reporter currently sends, excluding UDP and IP
  headers.

`availableBitrate`:
: Gauge, bits per second. The sending rate the congestion controller estimates
  is available.

`totalCongestionBlockedTime`:
: Counter, seconds. Time during which sending was blocked by congestion control.

`totalFlowBlockedTime`:
: Counter, seconds. Time during which sending was blocked by flow control.

`streamsOpened`:
: Counter. Streams opened.

`activeStreams`:
: Gauge. Streams currently open. Aggregated with `sum`.

`datagramsSent`, `datagramsReceived`:
: Counter. QUIC datagrams sent and received.

`datagramsLost`:
: Counter. QUIC datagrams declared lost.

## outbound-track

An `outbound-track` set describes a track for which the reporter is the
publisher on one session: the reporter sends its objects, whether the
subscription began with a SUBSCRIBE from the peer or a PUBLISH from the reporter.
Byte counts in track sets count object payload bytes.

`namespace`, `trackName`:
: Attribute. The track namespace, as a list of strings, and the track name.

`sessionId`:
: Attribute. The `id` of the `session` set.

`deliveryMode`:
: Attribute. `subgroup`, `datagram`, or `mixed` when objects were sent both ways during
  the lifetime of the set.

`priority`:
: Attribute, 0 to 255. The publisher priority of the objects in this set, where
  a lower value is a higher priority ({{MOQT}}). A reporter MUST omit this
  member if it sent objects at more than one publisher priority during the
  lifetime of the set. Publisher priority is a property of an object or
  subgroup, not of a track.

`objectsSent`:
: Counter. Objects sent.

`objectsSentByPriority`:
: Counter map, keyed by publisher priority. Objects sent, per publisher
  priority.

`bytesSent`:
: Counter, bytes. Object payload bytes sent.

`groupsSent`:
: Counter. Groups for which at least one object was sent.

`objectsDropped`:
: Counter. Objects that the reporter chose not to send, for example due to a
  delivery timeout or local policy.

`objectsDroppedByPriority`:
: Counter map, keyed by publisher priority. Objects the reporter chose not to
  send, per publisher priority.

`streamsReset`:
: Counter. Streams for this track reset by the reporter.

`subscriptions`:
: Gauge. Active subscriptions served by this track. Aggregated with `sum`.

`largestLocation`:
: Gauge. The largest group and object sent. Aggregated with `max`, comparing
  group first and then object.

## inbound-track

An `inbound-track` set describes a track for which the reporter is the
subscriber on one session: the reporter receives its objects.

`namespace`, `trackName`, `sessionId`, `deliveryMode`:
: As for `outbound-track`.

`objectsReceived`:
: Counter. Distinct objects received. An object received again is counted only in
  `duplicateCount`.

`bytesReceived`:
: Counter, bytes. Object payload bytes of the objects counted in `objectsReceived`.

`groupsReceived`:
: Counter. Groups for which at least one object was received.

`groupsCompleted`:
: Counter. Groups received in full, as determined by the end of each group.

`objectsLost`:
: Counter. Objects that the reporter expected and stopped waiting for without having
  received them completely. A reporter expects an object when the media packaging, an
  incomplete or reset subgroup stream, or a request to repair the track shows that it
  exists. A reporter MUST NOT count an object as lost only because it has not yet
  arrived, or only because its Object ID is skipped: Object IDs need not be
  consecutive ({{MOQT}}).

`objectsLate`:
: Counter. Objects received after the reporter counted them in `objectsLost`.

`duplicateCount`:
: Counter. Times that an object was received again after its first receipt.

`streamsReset`:
: Counter. Streams for this track reset by the sender.

`largestLocation`:
: Gauge. The largest group and object received. Aggregated with `max`,
  comparing group first and then object.

`interarrival`:
: Histogram, seconds. Time between consecutive received objects.

`latency`:
: Histogram, seconds. Time from the capture of an object's media to the receipt of
  the object. The capture time is the one that the media packaging carries, such as
  the capture timestamp of {{LOC}}. This member requires a clock synchronized with
  that of the publisher.

`groupDuration`:
: Histogram, seconds. Time from the first to the last object received in a
  group.

## subscription

`namespace`, `trackName`, `sessionId`:
: As for `outbound-track`.

`trackId`:
: Attribute. The `id` of the `inbound-track` or `outbound-track` set.

`requestId`:
: Attribute. The MoQT request ID of the subscription.

`state`:
: Attribute. One of `pending`, `active`, `done`, or `error`.

`paused`:
: Attribute, boolean. Whether the subscription is paused, as its PAUSED parameter
  gives ({{MOQT}}). With a version of {{MOQT}} that has a Forward State instead,
  `true` when the Forward State is 0.

`priority`:
: Attribute, 0 to 255. The subscriber priority in effect for the subscription:
  the value of the request or of its latest update, or the default of {{MOQT}}
  when neither carries one. A lower value is a higher priority.

`groupOrder`:
: Attribute. `ascending` or `descending`. The group order in effect for the
  subscription, as {{MOQT}} resolves it from the request and its response.

`responseTime`:
: Histogram, seconds. Time from sending the subscription request to receiving
  its response. The response to a REQUEST_UPDATE adds no observation.

`firstObjectTime`:
: Gauge, seconds. Time from the response that established the subscription to the
  first object sent or received on it.

`totalPauseTime`:
: Counter, seconds. Time during which the subscription was paused.

`repairRequestCount`:
: Counter. FETCH requests issued to recover objects missing from this
  subscription.

`errorCode`, `reason`:
: Attribute. The error code of the PUBLISH_DONE or REQUEST_ERROR that ended the
  subscription ({{MOQT}}), and a short reason phrase. Reported only in a set with
  `ended` set to `true`.

## media-source

A `media-source` set describes the output of an encoder at a publisher. Where a
member shares a name with a member of the WebRTC `outbound-rtp` or
`media-source` statistics {{WEBRTC-STATS}}, it has the same definition.

`trackId`:
: Attribute. The `id` of the `outbound-track` set carrying this media.

`kind`:
: Attribute. `audio`, `video`, or another media kind.

`codec`:
: Attribute. The codec string, as used in the MSF catalog.

`bitrate`:
: Gauge, bits per second. The encoded bitrate.

`framesEncoded`:
: Counter. Frames encoded.

`keyFramesEncoded`:
: Counter. Key frames encoded.

`framesPerSecond`:
: Gauge. Frames encoded per second.

`keyFrameInterval`:
: Gauge, seconds. Time between key frames.

`frameWidth`, `frameHeight`:
: Gauge, pixels. The encoded frame dimensions. Aggregated with `max`.

`totalEncodeTime`:
: Counter, seconds. Time spent encoding.

## inbound-media

An `inbound-media` set describes the input to a decoder at a subscriber. Where a
member shares a name with a member of the WebRTC `inbound-rtp` statistics
{{WEBRTC-STATS}}, it has the same definition, except for `jitter`
({{webrtc-stats}}).

`trackId`:
: Attribute. The `id` of the `inbound-track` set carrying this media.

`kind`, `codec`:
: As for `media-source`.

`bitrate`:
: Gauge, bits per second. The received media bitrate.

`framesReceived`:
: Counter. Frames received.

`framesDecoded`:
: Counter. Frames decoded.

`keyFramesDecoded`:
: Counter. Key frames decoded.

`framesDropped`:
: Counter. Frames dropped before or after decoding.

`framesPerSecond`:
: Gauge. Frames decoded per second.

`totalDecodeTime`:
: Counter, seconds. Time spent decoding.

`decodeQueue`:
: Gauge. Frames submitted to the decoder and not yet decoded.

`renderInterval`:
: Histogram, seconds. Time between the presentation of consecutive frames.

`jitter`:
: Gauge, seconds. Variation in the arrival time of frames relative to their capture
  time, computed as the interarrival jitter of {{RFC3550, Section 6.4.1}} with one
  frame in place of each packet. The arrival time of a frame is the time at which
  its last byte is received. This is distinct from the `interarrival` histogram of
  the `inbound-track` set.

`frameWidth`, `frameHeight`:
: Gauge, pixels. The decoded frame dimensions. Aggregated with `max`.

`concealedSamples`:
: Counter. Audio samples concealed.

## playback

A `playback` set describes the playback of one or more tracks at a subscriber.
Only a subscriber that plays the media reports it.

`trackIds`:
: Attribute. The `id` values of the `inbound-media` or `inbound-track` sets
  being played.

`renderGroup`:
: Attribute. The MSF render group being played.

`state`:
: Attribute. One of `startup`, `playing`, `paused`, `stalled`, or `ended`.

`startupTime`:
: Gauge, seconds. Time from the start of playback to the first rendered media.

`bufferLevel`:
: Gauge, seconds. Media buffered ahead of the playback position.

`targetLatency`:
: Gauge, seconds. The latency that the subscriber attempts to maintain.

`liveLatency`:
: Gauge, seconds. Time from the capture of the media being rendered to its rendering.
  The capture time is defined as for `latency` of the `inbound-track` set. This member
  requires a clock synchronized with that of the publisher.

`deadline`:
: Gauge, seconds. Time remaining until the next object must be available to
  avoid a stall.

`stallCount`:
: Counter. Playback stalls after startup.

`totalStallTime`:
: Counter, seconds. Time spent stalled after startup.

`pauseCount`:
: Counter. Times that playback was paused after startup, at the request of the
  user or the application, or because the platform suspended the application.

`totalPauseTime`:
: Counter, seconds. Time spent paused after startup. This time is not included
  in `totalStallTime`.

`objectsNotRendered`:
: Counter. Objects received but not rendered, for example because they arrived
  after their playback time.

`switchCount`:
: Counter. Switches between tracks in an alternate group.

## environment

An `environment` set describes conditions at the reporter that can affect playback
or encoding without being part of either.

`visible`:
: Attribute, boolean. Whether the application is visible to the user.

`networkType`:
: Attribute. One of `ethernet`, `wifi`, `cellular`, or `other`.

`downlinkEstimate`:
: Gauge, bits per second. The platform's estimate of the bandwidth of the network
  access, over all applications.

`networkRttEstimate`:
: Gauge, seconds. The platform's estimate of the round-trip time of the network
  access, over all applications.

`saveData`:
: Attribute, boolean. Whether the user asked for reduced data use.

`cpuPressure`:
: Attribute. One of `nominal`, `fair`, `serious`, or `critical`, in order of
  increasing load on the device, as defined in {{COMPUTE-PRESSURE}}.

`totalBlockedTime`:
: Counter, seconds. Total duration of the tasks that each kept the application from
  responding for 50 milliseconds or longer, such as the long tasks of
  {{LONGTASKS}}.

## Histograms {#histograms}

A histogram member is a map with the following fields:

* `count`: the number of observations;
* `sum`: the sum of the observations;
* `min` and `max`: OPTIONAL minimum and maximum observations;
* `bounds`: an OPTIONAL list of one or more bucket upper bounds, in ascending order;
  and
* `counts`: the number of observations in each bucket, with one more entry than
  `bounds`. It is present if and only if `bounds` is present.

An observation is counted in the first bucket whose upper bound is greater than or
equal to it, and in the last bucket when it is greater than every bound. This is
the explicit bucket histogram of {{OTEL}}. The reporter chooses the bounds, and
MUST NOT change them during the lifetime of the metric set.

## Extensions {#extensions}

A reporter MAY include members and metric set types not defined in this
document. The name of an extension member or extension type MUST be a reverse
domain name under the control of the defining party, such as
`com.example.gpuUtilization`. Receivers MUST ignore members and metric sets that
they do not understand.


# Metric Reports {#report}

A Metric Report carries metric sets from one reporter. It has the following
fields:

`version`:
: The version of this format, as a text string. Versions defined by Internet-Draft
  revisions consist of `draft-` and the two-digit number of the revision that last
  changed the format: for this document, `draft-00`. A collector MUST NOT interpret
  a report with a version that it does not support.

`reporter`:
: A map containing the reporter `id` ({{reporter-id}}). A relay ({{MOQT}}) also includes
  `relay` with the value `true`. The reporter's role in each session, and whether it
  publishes or subscribes to each track, are given by its metric sets ({{sets}}). The
  map MAY also contain a `userId`, an opaque identifier of the user that the
  application supplies, for example from the accounts of its service. How a `userId`
  is assigned and how long it persists are outside the scope of this document. The map
  MAY also contain a `displayName` for display ({{reporter-id}}), and the `client` and
  `location` maps described in {{client}}.

`generatedAt`:
: The time the report was generated, in milliseconds since the Unix epoch.

`sequence`:
: OPTIONAL. An integer that increases by one with each report that the reporter
  publishes in answer to one request for analytics ({{several-requests}}), from 0 in
  the first, so that a collector can detect missing reports. It continues when the
  reporter moves the analytics track to another collection point
  ({{redirection}}). On a session-level analytics track, the reports about one
  session form one sequence, also across a new SUBSCRIBE or PUBLISH of the track.

`base`:
: OPTIONAL. Present only in a delta report ({{delta-reports}}): the `generatedAt`
  of the complete sample that the report updates.

`sets`:
: A list of metric sets.

`reportRequest`:
: OPTIONAL. One endpoint's request for the other endpoint's reports, on a
  session-level analytics track ({{report-request}}).
  It is present only in reports on a session-level analytics track.

Because counters are cumulative, a lost report reduces the time resolution of the
data but does not lose counts.

A subscriber that plays several tracks together, such as audio and video, is one
reporter. Its reports carry the `inbound-track` and `inbound-media` sets of all of
these tracks, and a `playback` set whose `trackIds` names the tracks being played.
Its reporter `id` does not change when it switches from one track to another.

## Reporter Identifier {#reporter-id}

The reporter `id` is a text string of 1 to 64 characters from the set `A` to `Z`,
`a` to `z`, `0` to `9`, `-`, `_`, and `.`, so that it can be used as a Track
Namespace Field ({{analytics-namespace}}).

Reporter identifiers MUST be unique among the reporters whose reports a collector
can receive. An endpoint that is not configured with an `id` MUST generate one
with at least 64 bits from a cryptographically secure random generator, for
example as 16 hexadecimal digits. A reporter MUST keep its `id` for as long as it
runs, including when it moves an analytics track to another collection point or
another session ({{redirection}}), and MUST use a new one when it restarts and
reuses metric set identifiers.

A reporter MAY also give a `displayName`: UTF-8 text of 1 to 128 bytes in Unicode
Normalization Form C {{UAX15}}, without control or format characters, such as the
name of a relay or a channel in any script. It is for display only. A collector
MUST NOT use it to identify, match, deduplicate, or join reports; the `id` does
that. Names that look the same can differ in their bytes, and different names can
look the same.

## Complete Reports {#complete}

A receiver needs metric sets that seldom change, such as `session`, whenever it
starts to receive a track. The reports generated at one time that together carry
every current metric set that the reporter reports on the track are a complete
sample. A reporter MUST send a complete sample first, and again where its
receivers can start to receive the track; how often depends on the receivers it
serves and is the reporter's choice. In other reports, a reporter MAY omit a
metric set in which no member other than `timestamp` has changed since it was
last reported, or send delta reports ({{delta-reports}}).

When the entity that a metric set describes ceases to exist, the reporter SHOULD
report the set once more with its final values and `ended` set to `true`. It MUST
NOT report the set after that. A collector MUST NOT conclude from the absence of a
metric set in a report that its entity has ceased to exist.

## Delta Reports {#delta-reports}

A delta report carries only what has changed since a complete sample
({{complete}}), so that a reporter can report often at less cost on paths
without compression. It is a Metric Report with a `base` field: the
`generatedAt` of the complete sample that it updates. Delta reports are optional
for reporters and collectors alike. A reporter sends them only when the request
that it answers says that the collector accepts them (`deltaReports` in a catalog
({{catalog}}) or a report request ({{report-request}})), or when its configuration
says so for a collector that it configures.

Each metric set in a delta report carries its `type`, `id`, and `timestamp`, and
every member whose value differs from that member of the same metric set, by
`id`, in the complete sample. A receiver takes every other member from the
complete sample. A metric set that the complete sample does not contain appears
in full, and a metric set absent from a delta report is unchanged since the
complete sample. A metric set whose entity has ended appears with `ended` set to
`true`. When a member that the complete sample carries is no longer measured, the
reporter starts a new group with a complete sample instead of sending a delta
report. A receiver tells a delta report from a complete report by its `base`
field.

A delta report is relative to its complete sample, not to an earlier delta
report, so a receiver that misses one delta report loses only that report. A
receiver applies a delta report only when it holds the complete sample that
`base` names, and otherwise ignores it until the next complete sample.

On an analytics track, the delta reports that update a complete sample are later
objects of the group that starts with it ({{analytics-tracks}}). A collector that
does not support delta reports reads only the complete sample of each group.

## Client and Location {#client}

The `client` map describes the software and device of the reporter. Each of its
fields is OPTIONAL, and a reporter MUST omit a field that it cannot determine:

* `appName` and `appVersion`: the application, such as a media player;
* `browserName`, `browserVendor`, and `browserVersion`: the web browser that the
  application runs in, if any;
* `osName` and `osVersion`: the operating system; and
* `deviceType`: one of `desktop`, `phone`, `tablet`, `tv`, or `other`. A laptop
  is a `desktop`, and a set-top box is a `tv`.

The `location` map gives the approximate location of the reporter, as supplied
by its application. It contains a `country`, which is an ISO 3166-1 alpha-2 code
such as `US`, and OPTIONALLY a `region`, which is an ISO 3166-2 subdivision code
such as `US-AZ` {{ISO3166}}. It does not carry a more precise location. How the
application determines the location is outside the scope of this document.

## Data Model and Encodings {#encodings}

The metric sets in {{sets}} and the Metric Report defined in this section form a
data model that is independent of encoding. The CDDL {{CDDL}} in {{cddl}}
specifies that data model. Metric set types, member names, value types, and
units belong to the data model and are the same in every encoding.

This document defines one encoding of the data model:

JSON:
: The JSON {{JSON}} encoding, identified by the media type
  `application/moq-analytics+json`. It uses the field and member names of the
  data model as map keys and matches the encoding of the MSF catalog. Integers MUST be
  within the range that I-JSON {{RFC7493}} represents exactly.

Reporters and collectors MUST implement the JSON encoding. An additional encoding
is used only when a catalog ({{catalog}}) or local configuration ({{configured}})
selects it.

An additional encoding:

* MUST be identified by its own media type;
* MUST be able to represent every Metric Report that conforms to the CDDL in
  {{cddl}}, such that converting a report to the encoding and then to JSON
  yields the same metric sets, members, and values;
* MUST carry extension members and extension metric set types ({{extensions}})
  in a form that a receiver can skip, and that a collector can convert to JSON
  without knowing the definition of the extension; and
* MAY identify metric set types and members by the numeric identifiers of the
  registry described in {{iana}} rather than by name.

The data model is limited to values that JSON and a binary encoding can both
represent: maps with text keys, arrays, text strings, numbers, booleans, and
null. An encoder for an additional encoding MUST NOT emit byte strings, tags,
simple values other than false, true, and null, or non-finite floating-point
values, so that a report converts between encodings without loss.

## Example {#example}

The following JSON Metric Report contains five metric sets from an endpoint
that receives and plays one track:

~~~ json
{
  "version": "draft-00",
  "reporter": { "id": "c7f3a1" },
  "generatedAt": 1790438400250,
  "sequence": 42,
  "sets": [
    {
      "type": "session",
      "id": "session:1",
      "timestamp": 1790438400200,
      "role": "client",
      "transportId": "transport:1",
      "version": "draft-18",
      "binding": "quic",
      "state": "established",
      "setupTime": 0.084,
      "startedAt": 1790438220500,
      "sessionUid": "5c0f6e2a9d41b837"
    },
    {
      "type": "transport",
      "id": "transport:1",
      "timestamp": 1790438400200,
      "sessionId": "session:1",
      "bytesReceived": 48213377,
      "packetsLost": 112,
      "smoothedRtt": 0.031,
      "availableBitrate": 1800000
    },
    {
      "type": "inbound-track",
      "id": "inbound-track:1:video",
      "timestamp": 1790438400200,
      "namespace": ["example.com", "live"],
      "trackName": "video",
      "sessionId": "session:1",
      "deliveryMode": "subgroup",
      "objectsReceived": 5412,
      "objectsLost": 3,
      "largestLocation": { "group": 180, "object": 11 },
      "latency": {
        "count": 5412,
        "sum": 437.9,
        "bounds": [0.05, 0.1, 0.25, 0.5],
        "counts": [4101, 1122, 170, 16, 3]
      }
    },
    {
      "type": "subscription",
      "id": "subscription:1:2",
      "timestamp": 1790438400200,
      "namespace": ["example.com", "live"],
      "trackName": "video",
      "sessionId": "session:1",
      "trackId": "inbound-track:1:video",
      "requestId": 2,
      "state": "active",
      "paused": false,
      "firstObjectTime": 0.046
    },
    {
      "type": "playback",
      "id": "playback:1",
      "timestamp": 1790438400200,
      "trackIds": ["inbound-track:1:video"],
      "state": "playing",
      "bufferLevel": 1.35,
      "liveLatency": 2.1,
      "stallCount": 1,
      "totalStallTime": 0.42
    }
  ]
}
~~~
{: title="Example Metric Report"}


# Delivery over MoQT {#delivery}

## Analytics Tracks {#analytics-tracks}

A reporter delivers Metric Reports by publishing them as objects on an analytics
track. Analytics tracks are ordinary MoQT tracks, so subscription, relay
forwarding, caching, and FETCH all follow {{MOQT}}.

How a reporter places reports in groups, subgroups, streams, or datagrams is its
choice within {{MOQT}}, subject to the following:

* Each object carries exactly one Metric Report that can be decoded
  independently. A reporter MAY split the metric sets generated at one time
  across several objects, for example to limit object size.
* Group IDs increase with the time of the reports that they carry.
* A delta report is a later object of the group whose first objects carry its
  complete sample ({{delta-reports}}).
* The encoding is identified by the catalog ({{catalog}}) or by configuration
  ({{configured}}). The session-level analytics track ({{session-track}}) and
  the tracks that a report request asks for ({{report-request}}) use the JSON
  encoding. All objects on a track use the same encoding.

A reporter SHOULD assign analytics tracks a publisher priority that schedules
media objects ahead of analytics objects on the same session, so that analytics
use capacity that media leaves unused. A reporter MAY use the delivery timeout
mechanism of {{MOQT}} to discard reports that are no longer timely, and MAY send
small reports as datagrams.

A reporter that supports dynamic groups ({{MOQT}}) on an analytics track can keep
one group for many reports, and begins each group that a NEW_GROUP_REQUEST asks
for with a complete sample ({{complete}}). A subscriber that joins in the middle
of a group, or loses objects of it, obtains the group's complete sample by joining
the track at the current group ({{MOQT}}), by requesting a new group with
NEW_GROUP_REQUEST when the reporter supports dynamic groups, or by waiting for
the next group.

When MSF is in use, a reporter MAY compress objects using the compression
signaling defined in {{MSF}}.

## Collection Points {#collection-points}

A reporter publishes its analytics track to a collection point. The collection
point can be the edge relay to which the reporter is connected, a relay further
upstream, an origin, or a dedicated collector. The analytics track format
({{analytics-tracks}}), the Metric Report ({{report}}), and joining
({{joining}}) are the same at every collection point. Only the endpoint
differs, and it is selected by the catalog ({{catalog}}), by configuration
({{configured}}), by a report request from the server of the session
({{report-request}}), or
by redirection ({{redirection}}).

## Reverse-Path Delivery {#reverse-path}

In reverse-path delivery, a reporter publishes its analytics track on the same
MoQT session that it uses for media. For a subscriber, reports then travel
toward the publisher along the reverse of the media delivery path, and the first
collection point is the edge relay that serves the subscriber. For a publisher,
the first collection point is the relay that receives its media.

The edge relay terminates the reporter's session, so it can join the reporter's
metric sets with its own measurements of that session without additional signaling
({{joining}}). It can also aggregate the reports of many reporters before sending
them upstream ({{aggregation}}).

A client can also deliver its reports on its session-level analytics track
({{client-reports}}). That track ends at the server of the session, which does
not forward it.

A relay MUST NOT read, aggregate, or export the Metric Reports of other reporters
unless it is operated by, or on behalf of, the requesting party. Other relays
forward analytics tracks without reading them.

A relay that receives an analytics track on the reverse path does one of the
following:

Forward:
: The relay forwards the analytics track like any other track, to collection
  points that subscribe to it ({{collector-subscription}}). Reports MAY be
  protected end to end using {{SECURE-OBJECTS}} so that the relay cannot read
  them.

Aggregate:
: The relay consumes the reports, joins them with its own metric sets, and
  publishes the result on its own analytics track ({{aggregation}}). The relay
  MAY also forward the original reports.

Redirect:
: The relay directs the reporter to another collection point
  ({{redirection}}).

When the edge relay is not operated by or on behalf of the requesting party, or is
otherwise not a suitable collection point, the reporter delivers its reports to
another collection point, identified by a catalog `connectionURI` or by
configuration. The mechanisms in this document apply in the same way at that
collection point.

## Aggregation {#aggregation}

An aggregator, which is a collector or a relay that is a collection point, can
aggregate metric sets of the same type from several reporters, for example all
`playback` sets for one track, into a single metric set that it reports under its
own reporter `id`. In an aggregated metric set:

* the `sources` member MUST give the number of metric sets from which the gauges are
  aggregated, where a set that is itself aggregated counts as its own `sources`;
* each counter and counter map, and the `count`, `sum`, and `counts` of each
  histogram, accumulate the increases of the corresponding values in the sources. The
  first value received from a source is an increase from zero. A source that ends, or
  that is replaced by one with a new `id`, does not reduce them;
* a histogram omits `bounds` and `counts` when its sources use different bounds. Its
  `min` is the least and its `max` the greatest of the corresponding values, and each
  is omitted when a source does not report it;
* each gauge is aggregated by its rule ({{types}}), and is omitted when that rule is
  `none` or when any source does not report it. A `mean` is weighted by the
  `sources` of each set, which is 1 for a set that is not itself aggregated;
* an attribute is included only if it has the same value in every source; and
* members that identify a session, a peer, or another metric set (`sessionId`,
  `transportId`, `trackId`, `trackIds`, `sessionUid`, `peerReporterId`, `requestId`,
  and `sourceId`) are omitted.

The `timestamp` of an aggregated metric set is the time at which the aggregation
was performed. Gauges whose `timestamp` values differ by more than the reporting
interval in effect SHOULD NOT be aggregated. Metric sets with the `observer`
`peer` MUST NOT be aggregated with metric sets that their reporter measured
itself.

An aggregator MUST NOT aggregate metric sets from reporters whose reports it is
not permitted to read. An aggregated metric set is a claim of the aggregator, and
MUST NOT be presented as the observation of any single reporter.

## Redirecting Analytics {#redirection}

A collection point uses the following MoQT {{MOQT}} mechanisms to move analytics
delivery to another collection point:

* A collection point that does not accept an analytics track rejects the
  request that publishes it with a REQUEST_ERROR containing a Redirect, which
  names the URI of another collection point and, optionally, a different track.
* A collection point moves an established analytics track by sending GOAWAY on
  the request stream of that track. This migrates only the analytics track and
  leaves the reporter's media on the session unaffected.
* A server moves an entire session, including its analytics tracks, by sending
  GOAWAY on the control stream.

A reporter treats the new collection point in the same way as the original one.
It keeps its reporter `id`, continues `sequence`, and does not resend reports that
it has already delivered. A collector detects any gap from the `sequence` field,
and no counts are lost because counters are cumulative. A collection point that
redirects reporters is responsible for ensuring that the target collection point
accepts the reporters' authorization.

## Catalog-Directed Delivery {#catalog}

An MSF {{MSF}} or CMSF {{CMSF}} catalog requests analytics by declaring an
analytics track in its `publishTracks` array. The track object:

* MUST have a `packaging` value of `moqanalytics`;
* MUST have a `role` value of `metrics`;
* MUST have a `mimeType` value identifying the encoding ({{encodings}}); and
* MAY include the `connectionURI` and `authInfo` fields defined by {{MSF}}, to
  direct reports to a collector other than the catalog's origin and to give the
  authorization needed for publishing.

When `connectionURI` is absent, MSF specifies that the subscriber reuses the
session on which it received the catalog, which results in reverse-path delivery
({{reverse-path}}).

Analytics are opt-in. A subscriber MUST NOT publish an analytics track unless its
configuration enables reporting ({{configured}}); a catalog that declares such a
track does not by itself enable it. The configuration also determines which metric
sets the subscriber may report.

This document defines three additional track object fields:

`metricSets`:
: OPTIONAL. An array of one or more metric set types that the subscriber is asked to
  report. A subscriber SHOULD report those of the requested sets that it can measure
  and that its configuration permits, and SHOULD NOT report other sets. When the field
  is absent, the configuration of the subscriber determines the sets.

`reportInterval`:
: OPTIONAL. The requested time between reports, in integer milliseconds. A subscriber
  SHOULD use it, MAY use a longer one, and MUST NOT use a shorter one. When the field is
  absent, the configuration of the subscriber determines the interval.

`deltaReports`:
: OPTIONAL. `true` when the collector accepts delta reports ({{delta-reports}}).
  A subscriber sends delta reports only when this field is `true`, and otherwise
  sends complete reports. The default is `false`.

The `namespace` and `name` fields give the analytics track
({{analytics-namespace}}).

A subscriber that does not support the encoding identified by `mimeType` MUST
NOT publish that analytics track.

A publish track object follows the same structure as any other track object, so
`isLive` is required ({{MSF}}).

~~~ json
"publishTracks": [
  {
    "namespace": "analytics.example.com/v1/%reporterId%",
    "name": "analytics",
    "packaging": "moqanalytics",
    "isLive": true,
    "role": "metrics",
    "mimeType": "application/moq-analytics+json",
    "connectionURI": "moqt://collector.example.com:4443",
    "authInfo": {
      "cat": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9..."
    },
    "metricSets": ["transport", "inbound-track", "playback"],
    "reportInterval": 2000
  }
]
~~~
{: title="Catalog Requesting Analytics"}

Because CMSF uses the MSF catalog, the same declaration applies to CMSF
catalogs. A catalog MAY declare several analytics tracks, for example one with
a short interval for playback metrics and one with a long interval for
transport metrics.

## Reporter-Configured Delivery {#configured}

A reporter MAY be configured by its application or operator with a collector
endpoint, credentials, an analytics track, an encoding, metric sets, and a
reporting interval. The reporter establishes a MoQT session to the collector,
if needed, and publishes the analytics track as described in
{{analytics-tracks}}.

This mode supports deployments that do not use MSF, and lets publishers and
relays report to an operator's collector.

The configuration also determines which requests the reporter honors: those of
a catalog, those of the server of a session ({{session-track}}), or both, and
which metric sets it may report for each.

## Analytics Track Namespaces {#analytics-namespace}

The catalog, configuration, or report request ({{report-request}}) that requests an
analytics track gives its Track Namespace. When the request can apply to more
than one reporter, the namespace MUST contain the placeholder `%reporterId%`,
which each reporter replaces with its reporter `id`, so that each reporter
publishes a track of its own.

In a catalog, `%reporterId%` is an MSF variable ({{MSF}}). When the catalog's
URI fragment gives it a value that is a valid reporter `id` ({{reporter-id}}),
that value replaces the placeholder, and the reporter MAY also use it as its
reporter `id`. Otherwise the reporter replaces the placeholder with its own
reporter `id`.

A catalog can use the same variable in another publish track, such as one
carrying CMCD ({{CMCD-MSF}}), so that a collector can relate the tracks of one
player.

This document does not reserve a namespace for analytics tracks or prescribe how
such a namespace is structured. It can be part of the namespace of the publication,
or belong to another hierarchy, for example one that a service provider administers
for several publishers. For a publication with the namespace
`example.com/live/event1`, possible namespaces include:

| Hierarchy | Namespace of the analytics track |
|---|---|
| The publication | `example.com/live/event1/analytics/%reporterId%` |
| A common root | `analytics/example.com/live/event1/%reporterId%` |
| A common root with tenants | `analytics/tenant7/example.com/live/event1/%reporterId%` |
{: title="Examples of Analytics Track Namespaces"}

Under a common root, a collector can discover the analytics tracks of several
publications with one namespace prefix.

A reporter needs authorization to publish in the namespace of the analytics track,
separate from its authorization to subscribe to the publication. The `authInfo`
field of a catalog gives the authorization that is needed ({{MSF}}). Where
analytics tracks are within the namespace of the publication, the authorization
given to subscribers SHOULD be limited to the analytics tracks, so that it does
not allow them to publish other tracks of the publication.

A collector MUST NOT derive the publication or the tracks that a report describes
from the namespace of the analytics track. They are given by the `namespace` and
`trackName` members of the metric sets in the report ({{cardinality}}).

## Collector Subscription {#collector-subscription}

A reporter MAY publish its analytics track continuously within a namespace that
collection points can subscribe to. Collectors then subscribe only to the
reporters and tracks they need, and relays cache recent reports for later
retrieval with FETCH. Because analytics tracks from many reporters can share a
namespace, a collection point that subscribes to that namespace at an upstream
relay receives the analytics tracks forwarded by every relay below it.

## Session-Level Analytics Track {#session-track}

The two endpoints of a MoQT session can send each other Metric Reports about that
session on a session-level track ({{MOQT}}). Such a track belongs to one session,
is managed by the MoQT implementation rather than the application, is not
forwarded by relays, and needs no announced namespace. Each endpoint has its own
track:

* the server's track carries the server's view of the session
  ({{server-reports}}) and its request for the client's reports
  ({{report-request}}); and
* the client's track carries the client's own Metric Reports about the session
  ({{client-reports}}).

The client subscribes to the server's track. The client's track reaches the
server either way: the server subscribes to it, or the client publishes it when
the server's report request asks for them.

{{RELAY-ANALYTICS}} describes the track from the side of a relay that is the
server of the session.

### The .session/analytics Track {#session-track-format}

The track has a Track Namespace of one field, `.session`, and the Track Name
`analytics`. Either endpoint of a session MAY serve it. An endpoint requests the
other's track with SUBSCRIBE, and a client can also deliver its own with PUBLISH
({{client-reports}}). The Full Track Name is the same in every case: a SUBSCRIBE
asks for the track of the endpoint that receives it, and a PUBLISH offers the
track of the endpoint that sends it.

Each endpoint has one such track, which carries all of its reports about the
session. Each endpoint narrows the other's reports with the metric sets and the
interval that its report request asks for ({{report-request}}). A later document can define
further session-level tracks, for example for part of an endpoint's reports.

An endpoint that does not serve the track rejects the request with
DOES_NOT_EXIST, as {{MOQT}} requires for an unrecognized session-level track.
The request therefore also tests for support, and the requesting endpoint MUST
continue the session when it is rejected.

The track carries Metric Reports in the JSON encoding ({{encodings}}), mapped to
Groups and Objects as for other analytics tracks ({{analytics-tracks}}). The
endpoint that serves or publishes the track:

* sends reports only while the subscription is established and not paused;
* SHOULD use the publisher priority 255, the lowest, so that reports yield to
  media; and
* MAY end the track at any time with PUBLISH_DONE.

A server chooses its reporting interval within what the client's report request
asks for. A client uses the
interval that the server's report request asks for, or that its configuration
gives ({{client-reports}}).

A reporter that is not part of the MoQT implementation, such as a media player,
gives its reports to the implementation, which serves or publishes the track. Each endpoint
joins the reports that it receives with its own by the session on which they
arrive.

### Reports from the Server {#server-reports}

The server's reports describe only the session on which they are served: a
`session` set, a `transport` set as measured by the server, and sets for the
tracks and subscriptions on the session. {{RELAY-ANALYTICS}} gives the metric
sets that a relay reports there. They include measurements that the client
cannot make itself, such as the loss and congestion of the media that the server
sends.

The `session` set carries the session UID ({{session-uid}}), also when the
server did not send the SESSION_UID Setup Option.

The `generatedAt` of each report is taken from the server's clock. With the
round-trip time of the session, a client can estimate the difference between its
clock and the server's.

A client MAY pass on the metric sets that it receives on the track
({{passing-on}}).

A client whose configuration enables reporting SHOULD subscribe to the server's
track, so that it receives the server's report request.

Without a report request from the client, the server sends the minimum: its
`session` set, with the session UID, and its own report request. A server always
includes its `session` set; a client's `metricSets` selects which further sets it
sends. A client asks
for more of the server's metric sets with a report request of its own on its
track ({{report-request}}); the server honors it as its policy allows, and MAY
send less.

### Reports from the Client {#client-reports}

The client's track carries the client's own Metric Reports about the session.
The server asks for them in either of two ways, or both, as its configuration
decides:

* it subscribes to the track; or
* it gives a report request without `connectionURI` ({{report-request}}), and the
  client then publishes the track on the session with PUBLISH.

The client's MoQT implementation, not its application, publishes the track, as
{{MOQT}} requires for session-level tracks. The server MAY refuse the PUBLISH. A
server that has accepted the client's PUBLISH does not also subscribe to the
track, and a client that serves the server's subscription to the track does not
also publish it. A server MAY give a report request first and subscribe to the
track only if the client has not published it after a time of the server's
choosing. When the client's PUBLISH and the server's SUBSCRIBE cross, the server
keeps the PUBLISH and ends its subscription. The client ends a track that it
published with PUBLISH_DONE when the server's report request no longer asks for
its reports on the session, unless it still carries its own report request on
the track.

Analytics are opt-in here as well. A client MUST NOT serve or publish the track
unless its configuration enables reporting for the server of the session
({{configured}}); a server that subscribes to the track or asks for it in a
report request does not by itself enable it. A client that does not serve the
track rejects the request with DOES_NOT_EXIST ({{session-track-format}}), and a
client that does not publish it gives no answer to the report request, so
neither tells the server whether the client implements the track. A client MAY
publish its track only to carry its own report request, in reports without
metric sets; such reports carry no measurements.

The client reports what concerns the session on which the track is served, as
its configuration permits: the `session`, `transport`, and `requests` sets of
the session; the `outbound-track`, `inbound-track`, and `subscription` sets of
the tracks that it sends or receives on the session; the `media-source`,
`inbound-media`, and `playback` sets of those tracks; and its `environment` set.
It MAY also include the metric sets of an earlier session of its own that has
ended, such as final sets that it could not send before that session ended,
together with that session's `session` set. Each keeps its `id` and `timestamp`,
and the server joins them to that session by the `sessionUid` of its `session`
set, not to the session on which they arrive. Because the earlier session may
have been with another server, a client includes them only as its configuration
permits.

When the server's report request ({{report-request}}) has `metricSets`, the
client SHOULD report each of those sets that it can measure and that its
configuration permits, and SHOULD NOT report other sets. It applies
`reportInterval` and `deltaReports` as it applies the catalog fields of the same
names ({{catalog}}). For a field that the request does not have, its
configuration decides, and without `deltaReports` the client sends complete
reports. A server MAY ignore metric sets that it did not request.

Delivery on the client's track is reverse-path delivery ({{reverse-path}}) that
ends at the server. The server joins the reports with its own metric sets for
the session without an identifier ({{joining}}), and no namespace is announced
for each client. The operator of the server asked for the reports, and is their
requesting party.

### Report Requests {#report-request}

Either endpoint MAY include a `reportRequest` field in its reports on its
session-level analytics track ({{report}}). A report request is the request of
that endpoint's operator for the other endpoint's reports about this session:
which metric sets, how often, and, from a server, where. A reporter MUST NOT
include `reportRequest` in other reports, and a receiver ignores it there.

A server's report request asks for the client's reports ({{client-reports}}). A
client's report request asks for the server's reports on the server's track
({{server-reports}}).

The `reportRequest` map has the following fields, each OPTIONAL:

`metricSets`, `reportInterval`, `deltaReports`:
: As for the catalog fields of the same names ({{catalog}}), for the reports that
  the endpoint asks for.

`connectionURI`:
: Only from a server. The URI of a collection point at which the server asks for
  the client's reports.

`namespace`, `trackName`:
: Only from a server. The Track Namespace, as a list of strings, and the Track
  Name of the analytics track on which the server asks for the client's reports
  at that collection point ({{analytics-namespace}}). Present only with
  `connectionURI`, and a server that gives `connectionURI` MUST give both.

`authInfo`:
: Only from a server. The authorization for publishing that track, as for the
  field of the same name in an MSF track object ({{MSF}}).

~~~ json
"reportRequest": {
  "connectionURI": "moqt://collector.example.net:4443",
  "namespace": ["analytics", "edge7", "%reporterId%"],
  "trackName": "analytics",
  "authInfo": {
    "cat": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "metricSets": ["transport", "inbound-track", "playback"],
  "reportInterval": 5000,
  "deltaReports": true
}
~~~
{: title="A Server's Report Request"}

~~~ json
"reportRequest": {
  "metricSets": ["session", "transport", "subscription"],
  "reportInterval": 2000
}
~~~
{: title="A Client's Report Request"}

A server's report request without `connectionURI` asks for the client's reports
on this session, on the client's session-level analytics track
({{client-reports}}). With `connectionURI`, `namespace`, and `trackName`, it asks
for them at that collection point instead: the client publishes that track
there, and establishes a MoQT session to it if needed, as for
reporter-configured delivery ({{configured}}). Either way, the server can also
subscribe to the client's session-level analytics track.

A report request applies only to the reports that it asks for. It does not
change the analytics tracks that the client delivers for other requests, such as
a catalog's, whether on this session or at other collection points, and concerns
only the session on which it is sent.

Each `reportRequest` map replaces the one before it. An endpoint that gives a
report request includes it in every report in which it includes every current
metric set that it reports on the track ({{complete}}), and in the first report
after the request changes. A report without `reportRequest` leaves the request
in effect unchanged, and an empty `reportRequest` withdraws it. The latest
report request received is in effect until the session ends. When a server's
request changes, the client moves the track that it asks for accordingly. As
after a Redirect, it does not resend reports that it has already delivered, and
`sequence` continues.

A report request does not enable reporting, and does not widen the metric sets
that the receiving endpoint's configuration or policy permits. A client honors a
server's report request only when its configuration enables reporting for the
server of the session.

### Requests from Several Sources {#several-requests}

A client can receive requests for analytics from three sources: a catalog, on
behalf of the service that publishes the content; the server of its session, in
a report request or by subscribing to the client's track, on behalf of the server's
operator; and its own configuration. They are separate requests, each with its
own requesting party. The client honors each one that its configuration allows,
with the metric sets and the interval that each one asks for, and none of them
cancels another.

The client's configuration prevails over every request. It can limit the
collection points to which the client delivers reports. A client that a catalog
or a report request directs to a collection point that its configuration does not
permit
does not send those reports, there or elsewhere. How a server or a service
responds to a client that does not send the reports it asks for is outside the
scope of this document.


# Joining Reports {#joining}

Each reporter observes part of a delivery: a subscriber observes playback and the
last hop, each relay observes its own sessions and cache, and a publisher observes
encoding and the first hop. A collector can join their metric sets when it can
determine which of them describe the same MoQT session.

Both endpoints of a session can report a `session` set for it. Their metric sets
are joined in one of the following ways:

Implicit binding:
: When a reporter uses reverse-path delivery ({{reverse-path}}), including on
  its session-level analytics track ({{client-reports}}), the collection point
  at the other end of the session knows the session on which the reports
  arrive. It records the reporter's `id` in the `peerReporterId` member of its
  own `session` set, and an aggregating relay can join the metric sets
  directly.

Session UID:
: When reports are delivered to another collection point, both endpoints report
  the session UID ({{session-uid}}) in the `sessionUid` member of their
  `session` sets, and a collector joins sets with equal values.

  A server also reports the session UID in the `session` set on its
  session-level analytics track ({{server-reports}}), so a client that passes on
  that set ({{passing-on}}) passes on the value with it.

A collection point that has neither can only infer which metric sets belong
together, for example from the network address of the peer, the start of the
session, its tracks, and byte counts that grow alike. Several sessions of one
address are separate sessions. A collector SHOULD record that such a join is
inferred, and SHOULD NOT make it when more than one session fits.

A relay relates its downstream and upstream sessions through the tracks that it
forwards, as described by its `inbound-track` and `outbound-track` sets. A
collector can therefore follow a track from publisher to subscriber across the
joined sessions along its path.

Joining metric sets by time also requires that reporters' clocks are
synchronized. Collectors SHOULD allow for clock differences between reporters
when joining their metric sets. A collector can estimate the difference for a
reporter by comparing `generatedAt` with the time at which its reports arrive.

## Passing On the Peer's Metric Sets {#passing-on}

An endpoint can receive metric sets about a session from the other endpoint of that
session, on the peer's session-level analytics track ({{session-track}}). It MAY
include them in its own Metric Reports, so that a collector without a connection
to the peer receives both views of the session. A reporter that does so:

* sets the `observer` member of each such metric set to `peer`;
* replaces its `id`, and the members in it that refer to other metric sets, such as
  `sessionId` and `trackId`, so that they are unique and consistent among its own; and
* leaves its other members, including `timestamp` and `sessionUid`, unchanged.

It does not pass on the peer's `reportRequest`, which can carry authorization.

The result is a claim of the reporter that sends it. A collector that also receives
the peer's own reports SHOULD prefer them.

## SESSION_UID Setup Option {#session-uid}

A MoQT server MAY include the SESSION_UID Setup Option in its SETUP message
({{MOQT}}) when the session uses a version of MoQT whose variable-length
integers can encode 64 bits. Its Type is even, so its value is a single
variable-length integer: a 64-bit value from a cryptographically secure random
generator, new for each session. A server MUST NOT use the same value for more
than one session, and MUST NOT derive it from an identifier of the client's
user or device.

A client MUST NOT send the SESSION_UID Setup Option, and a server MUST ignore one
that it receives.

Metric Reports carry the value as 16 lowercase hexadecimal digits rather than as a
JSON number, because some JSON implementations cannot represent every 64-bit
integer exactly.

A server that serves the session-level analytics track reports the session UID
in its `session` set there ({{server-reports}}), also when it did not send the
option, for example because the session uses a version of MoQT whose
variable-length integers cannot encode 64 bits. It assigns the value under the
rules above, and reports the value that it sent in the option, if it sent one.
A client can thus learn the session UID when SETUP did not carry it, or when its
MoQT implementation does not give it the Setup Options.

A client that receives the option, or the session UID on the server's track,
SHOULD report its value in the `sessionUid` member of its `session` set for the
session, and the server reports the same value in its own `session` set. A relay
that is the client of an upstream relay reports the value that the upstream
relay sent for that session. Endpoints that do not implement this document
ignore the option, as {{MOQT}} requires for unknown Setup Options.

An implementation MAY use the session UID as the identifier of the session in its
qlog {{MOQ-QLOG}}, so that metric sets and event traces of one session can be
joined.


# Export to Monitoring Systems {#export}

Exporting metric sets to other monitoring systems, such as those that use
OpenMetrics {{OPENMETRICS}} or OpenTelemetry {{OTEL}}, is outside the scope of this
document, as are the records that implementations keep of their own operation,
such as access logs. Metric sets do not carry event traces, for which qlog
{{MOQ-QLOG}} can be used.

The following note is informative. Implementations that export metric sets can
keep their metric names alike by joining with underscores the prefix `moq`, the
metric set type with hyphens replaced by underscores, the member name converted
from lowerCamelCase to lowercase words, and the suffix `total` for a counter. For
example, `objectsLost` of an `inbound-track` set becomes
`moq_inbound_track_objects_lost_total`.


# Mappings from Existing Vocabularies

## WebRTC Statistics {#webrtc-stats}

The metric sets in this document follow the model of the WebRTC statistics API
{{WEBRTC-STATS}}, and media members share names with WebRTC statistics where
the definitions match. The following WebRTC statistics types correspond to
metric set types:

| WebRTC type | Metric set type |
|---|---|
| `outbound-rtp`, `media-source` | `media-source` |
| `inbound-rtp` | `inbound-media` |
| `candidate-pair`, `transport` | `transport` |
| `codec` | `codec` member of media sets |
{: title="WebRTC Statistics Types"}

The following members differ from their WebRTC counterparts:

* `currentRoundTripTime` corresponds to `latestRtt` or `smoothedRtt`, depending
  on how the implementation computes it;
* `availableOutgoingBitrate` corresponds to `availableBitrate`;
* `jitter` of an `inbound-media` set is computed per frame, from the time at which
  the last byte of each frame is received, whereas RTP `jitter` is computed per
  packet. For video, whose frames span several packets, it does not include the
  spread of the packets of a frame, and the two are not comparable;
* `pauseCount` and `totalPauseTime` of a `playback` set count pauses that the
  user or the application requested, whereas `pauseCount` and
  `totalPausesDuration` of `inbound-rtp` count intervals of more than five
  seconds without a rendered video frame. `totalPauseTime` of a `subscription`
  set counts the time that the MoQT subscription was paused; and
* RTP `jitter` is not equivalent to object `interarrival` in an
  `inbound-track` set.

A MoQT implementation MUST NOT report a member derived from a WebRTC statistic
that it has not collected at the corresponding point.

## WebTransport Statistics {#webtransport-stats}

An application in a web browser obtains transport measurements from the
`getStats()` method of the WebTransport API {{WEBTRANSPORT-API}}. A reporter
includes the `transport` members that it can derive, and omits the others or the
whole set, as
{{optionality}} requires.

| WebTransport statistic | Member of `transport` |
|---|---|
| `bytesSent` + `bytesSentOverhead` | `bytesSent` |
| `bytesReceived` | `bytesReceived` |
| `packetsSent`, `packetsReceived` | `packetsSent`, `packetsReceived` |
| `minRtt`, `smoothedRtt` | `minRtt`, `smoothedRtt`, in seconds |
| `rttVariation` | `rttVar`, in seconds |
| `estimatedSendRate` | `availableBitrate` |
| `datagrams.lostOutgoing` | `datagramsLost` |
{: title="WebTransport Connection Statistics"}

Three values of the API differ from members with the same name:

* `bytesSent` excludes framing and retransmissions, and corresponds to the member
  only together with `bytesSentOverhead`. A reporter that has only one of the two
  omits the member.
* `packetsLost` decreases when a packet that was declared lost arrives. A reporter
  MUST NOT report it as the member `packetsLost`, which is a counter, unless it
  accumulates the increases.
* `datagrams.maxDatagramSize`, an attribute and not a statistic, is the largest
  payload that an application can send in one datagram, which is smaller than
  the member `maxDatagramSize` by the QUIC and WebTransport framing. A reporter
  MUST NOT report it as the member.

The API has no equivalent of `latestRtt`, `congestionWindow`, `bytesInFlight`,
`maxDatagramSize`, `totalCongestionBlockedTime`, `totalFlowBlockedTime`,
`streamsOpened`, `activeStreams`, `datagramsSent`, and `datagramsReceived`. An
application can count the streams and datagrams that it uses itself. The
remaining members are available only from the other endpoint, whose `transport`
set a reporter can pass on ({{passing-on}}).

## CMCD and CMSD

Common Media Client Data {{CMCD}} and Common Media Server Data {{CMSD}} carry
client and server delivery information in HTTP adaptive streaming.
{{CMCD-MSF}} carries the Event Mode keys of CMCD over MoQT on an MSF event
timeline track. Keys tied to an HTTP request, such as `dl`, are not carried.
CMCD gives times in milliseconds and bitrates in kilobits per second. The
following correspondence is informative:

| Key | Concept | Member |
|---|---|---|
| CMCD `bl` | buffer length | `playback.bufferLevel` |
| CMCD `bsa` | buffer starvations since session start | `playback.stallCount` |
| CMCD `bsda` | buffer starvation time since session start | `playback.totalStallTime` |
| CMCD `dfa` | dropped frames since session start | `inbound-media.framesDropped` |
| CMCD `dl` | deadline | `playback.deadline` |
| CMCD `ltc` | live latency, from availability at the origin | `playback.liveLatency` |
| CMCD `msd` | media start delay | `playback.startupTime` |
| CMCD `mtp` | measured throughput | `inbound-media.bitrate` |
| CMCD `sta` | player state | `playback.state` |
| CMSD `etp` | estimated throughput | `transport.availableBitrate` |
{: title="CMCD and CMSD Correspondence"}

CMCD measured throughput is a client measurement of achieved throughput,
whereas CMSD estimated throughput is a server estimate. A CMSD maximum
suggested bitrate is a recommendation rather than a measurement and has no
corresponding member.


# Security Considerations {#security}

Metric Reports can influence operational decisions such as rate adaptation,
relay selection, and capacity planning, and are therefore targets for
spoofing, injection, and replay.

A Metric Report MUST NOT be assumed to be accurate merely because it arrived over
an authenticated MoQT session. A subscriber can report incorrect playback state,
and a relay can report incorrect operational state. Collectors SHOULD treat
reports as claims made by the named reporter. The reporter `id` and the `relay`
member are themselves asserted by the reporter. A collector SHOULD associate them
with the authenticated session or token with which the reports were published, and
SHOULD reject reports that use the `id` of another reporter.

A catalog that includes a `connectionURI` directs subscribers to connect to
another endpoint. A subscriber MUST NOT follow a `connectionURI` from a catalog
that it did not receive from an authenticated, authorized source, since otherwise
an attacker could direct subscribers to connect to arbitrary hosts. Tokens in the
catalog SHOULD be scoped to the analytics track and have a short lifetime.

A `connectionURI` in a report request ({{report-request}}) also directs a client
to another endpoint. A client MUST NOT follow a `connectionURI` from a report
request that it did not receive from the server of an authenticated MoQT session.
Tokens in a report request SHOULD be scoped to the analytics track and have a
short lifetime. A report request lets a server ask for reports at another
collection point, as a catalog can. It gives
the server no control over analytics tracks that the client delivers for other
requests, and does not enable reporting.

Collectors and relays SHOULD limit the size and rate of Metric Reports and the
number of distinct metric sets accepted from each reporter, to limit resource
exhaustion. Relays SHOULD apply the same authorization to analytics tracks as
to other tracks. When relays must not read analytics, the reporter can protect
objects end to end using {{SECURE-OBJECTS}}.

A relay that reads or aggregates the reports of other reporters learns their
contents, so only relays operated by or on behalf of the requesting party do so
({{reverse-path}}). Aggregated metric sets are claims by the aggregating relay,
and collectors SHOULD weigh them according to their trust in that relay. Metric
sets with the `observer` `peer` are claims of the reporter that passes them on,
not of the peer.

A reporter follows a Redirect or GOAWAY only from the peer of an authenticated
MoQT session, as {{MOQT}} specifies. Redirection could otherwise be used to
divert reports to an unintended collector.


# Privacy Considerations {#privacy}

Metrics can reveal track names, viewing behavior, network characteristics,
device capabilities, and topology, and can be used to identify or track users.

A reporter `id` SHOULD NOT be derived from a stable hardware identifier, such as a
network interface hardware address, and subscribers SHOULD use a reporter `id`
that is not linkable across runs of the application unless the user has agreed
otherwise. A reporter keeps its `id` while it runs ({{reporter-id}}), so the
reports of one run are linkable, also across the sessions to which it moves.
Collectors SHOULD aggregate subscriber metrics where individual detail is not
needed, and SHOULD document retention policies for subscriber metrics.

Track namespaces and names reveal what a user watches. They reach only the
recipients of the reports, which already know them or which the user chose: the
service that publishes the content, the operator of a relay that carries the
track, or a collector that the reporter's configuration names ({{cardinality}}).

A `userId` ({{report}}) links a user's reports across sessions. A reporter MUST
NOT include one unless its application or configuration supplies it, and
collectors SHOULD treat it as personal data. The same applies to a `displayName`
({{reporter-id}}), which can name a person.

The `client` and `location` maps ({{client}}) can help to identify a user,
particularly in combination. A reporter SHOULD include only the fields that the
collector needs, and MUST NOT include a `location` unless its application or
configuration supplies it.

Members of the `environment` set can help to identify a device when they are
combined over time. A reporter SHOULD include the set only when it is requested, and
SHOULD sample it no more often than it sends reports.

The session UID links a client's reports to the server's records of the same
session. It is new for every session ({{session-uid}}) so that it does not link
a client's sessions to one another. Anyone who knows a session's UID can send
reports under it, so endpoints and collectors SHOULD keep it out of public data
and out of logs that others can read. An implementation that copies metric sets
outside Metric Reports, for example to a monitoring system ({{export}}), SHOULD
include the session UID only where the copy has the same access control and
retention as the reports. Aggregation at a relay ({{aggregation}}) can reduce the
amount of per-subscriber data that leaves the edge.

A client's session-level analytics track gives the operator of the server the
client's own reports, which that operator would otherwise forward without
reading, or not receive at all. A client serves or publishes the track only
when its configuration enables reporting for the server of the session
({{client-reports}}), and the configuration determines which metric sets it
reports there. Metric sets of an earlier session that it includes tell the
operator of the server about that session, including its tracks and its session
UID, also when that session was with another server.


# IANA Considerations {#iana}

This document requests that IANA register the following entry in the "Setup
Options" registry established by {{MOQT}}:

| Type | Name | Specification |
|---|---|---|
| TBD (even value) | SESSION_UID | {{session-uid}} |
{: title="Setup Option Registration"}

RFC Editor: please remove this paragraph before publication. Until a value is
assigned, experimental implementations use 0xA11C1C.

This document uses the session-level track name `analytics` under the `.session`
namespace ({{session-track}}). Its registration in the "Session-Level Track
Names" registry established by {{MOQT}} is requested by {{RELAY-ANALYTICS}}.

This document requests that IANA register the following media type {{!RFC6838}}:

Type name:
: application

Subtype name:
: moq-analytics+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: The same as for `application/json` ({{JSON}}).

Security considerations:
: See {{security}} and {{privacy}} of this document.

Interoperability considerations:
: See {{encodings}} of this document.

Published specification:
: This document

Applications that use this media type:
: Publishers, subscribers, relays, and collectors of MoQT analytics

Fragment identifier considerations:
: The same as for `application/json` ({{JSON}}).

Additional information:
: N/A

Person and email address to contact for further information:
: See the Authors' Addresses section of this document.

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: See the Authors' Addresses section of this document.

Change controller:
: IETF

A future revision is expected to request:

* registration of the MSF packaging value `moqanalytics`, if MSF establishes a
  registry for packaging values; and
* a registry of metric set types and members, recording for each its name, a
  numeric identifier, its value type and unit, and its defining specification.
  Encodings that identify members by number ({{encodings}}) use these
  identifiers.


# Use of Generative AI
{:numbered="false"}

Generative AI tools were used to assist with drafting and editing text for this
document. All AI-generated content was reviewed and approved by the author.


--- back

# CDDL {#cddl}

The following CDDL {{CDDL}} specifies the Metric Report data model. It applies
directly to the JSON encoding; other encodings represent it as described in
{{encodings}}.

~~~ cddl
metric-report = {
  version: tstr,
  reporter: reporter,
  generatedAt: timestamp,
  ? sequence: uint,
  ? base: timestamp,               ; delta reports only
  sets: [* metric-set],
  ? reportRequest: report-request,
  * ext-key => any,
}

reporter = {
  id: tstr .regexp "[A-Za-z0-9._-]{1,64}",
  ? relay: true,
  ? displayName: tstr .size (1..128),  ; for display only
  ? userId: tstr,
  ? client: client,
  ? location: reporter-location,
  * ext-key => any,
}

client = {
  ? appName: tstr,
  ? appVersion: tstr,
  ? browserName: tstr,
  ? browserVendor: tstr,
  ? browserVersion: tstr,
  ? osName: tstr,
  ? osVersion: tstr,
  ? deviceType: "desktop" / "phone" / "tablet" / "tv" / "other",
  * ext-key => any,
}

; ISO 3166-1 alpha-2 country and ISO 3166-2 subdivision
reporter-location = {
  country: tstr .regexp "[A-Z]{2}",
  ? region: tstr .regexp "[A-Z]{2}-[A-Z0-9]{1,3}",
}

; Only on a session-level analytics track
report-request = {
  ? connectionURI: tstr,           ; from a server only
  track-ref,                       ; with connectionURI only
  ? authInfo: { * tstr => any },   ; as in an MSF track object
  ? metricSets: [+ tstr],
  ? reportInterval: uint,          ; milliseconds
  ? deltaReports: bool,
  * ext-key => any,
}

; Extension keys are reverse domain names, e.g., "com.example.fooBar"
ext-key = tstr .regexp ext-re
ext-re = "[a-z0-9-]+([.][a-z0-9-]+)+[.][A-Za-z][A-Za-z0-9-]*"

timestamp = uint     ; milliseconds since the Unix epoch
seconds = number     ; duration or cumulative time
counter = uint       ; cumulative over the lifetime of the set
bps = number         ; bits per second

histogram = {
  count: uint,
  sum: number,
  ? min: number,
  ? max: number,
  ? (
    bounds: [+ number],  ; ascending upper bounds
    counts: [+ uint],    ; one more entry than bounds
  )
}

location = {
  group: uint,
  object: uint,
}

set-common<T> = (
  type: T,
  id: tstr,
  timestamp: timestamp,
  ? sources: uint,   ; aggregated sets only
  ? observer: "self" / "peer",
  ? ended: bool,
)

; Pairs in ascending order of key
counter-map<K> = [* [key: K, count: counter]]

track-ref = (
  ? namespace: [* tstr],
  ? trackName: tstr,
)

; Other specifications add metric set types to $metric-set, and
; members to the $$ sockets.
metric-set = $metric-set / extension-set
$metric-set /= session-set / requests-set / transport-set /
               outbound-track-set / inbound-track-set /
               subscription-set / media-source-set /
               inbound-media-set / playback-set / environment-set

session-set = {
  set-common<"session">,
  ? role: "client" / "server",
  ? transportId: tstr,
  ? version: tstr,
  ? binding: "quic" / "webtransport",
  ? state: "connecting" / "established" / "draining" / "closed",
  ? setupTime: seconds,
  ? startedAt: timestamp,
  ? goawayCount: counter,
  ? sessionUid: tstr .regexp "[0-9a-f]{16}",
  ? peerReporterId: tstr,
  ? errorCode: uint,               ; with "ended" only
  ? reason: tstr,                  ; with "ended" only
  * $$session-members,
  * ext-key => any,
}

requests-set = {
  set-common<"requests">,
  kind: "subscribe" / "fetch" / "publish" / "publish-namespace" /
        "subscribe-namespace" / "subscribe-tracks" / "track-status" / tstr,
  direction: "outgoing" / "incoming",
  ? sessionId: tstr,
  ? count: counter,
  ? succeeded: counter,
  ? failed: counter,
  ? cancelled: counter,
  ? active: uint,
  ? responseTime: histogram,
  ? errorCodes: counter-map<uint>,
  * ext-key => any,
}

transport-set = {
  set-common<"transport">,
  ? sessionId: tstr,
  ? bytesSent: counter,
  ? bytesReceived: counter,
  ? packetsSent: counter,
  ? packetsReceived: counter,
  ? packetsLost: counter,
  ? latestRtt: seconds,
  ? minRtt: seconds,
  ? smoothedRtt: seconds,
  ? rttVar: seconds,
  ? congestionWindow: uint,
  ? bytesInFlight: uint,
  ? maxDatagramSize: uint,
  ? availableBitrate: bps,
  ? totalCongestionBlockedTime: seconds,
  ? totalFlowBlockedTime: seconds,
  ? streamsOpened: counter,
  ? activeStreams: uint,
  ? datagramsSent: counter,
  ? datagramsReceived: counter,
  ? datagramsLost: counter,
  * ext-key => any,
}

delivery-mode = "subgroup" / "datagram" / "mixed"

priority = uint .le 255

outbound-track-set = {
  set-common<"outbound-track">,
  track-ref,
  ? sessionId: tstr,
  ? deliveryMode: delivery-mode,
  ? priority: priority,
  ? objectsSent: counter,
  ? objectsSentByPriority: counter-map<priority>,
  ? bytesSent: counter,
  ? groupsSent: counter,
  ? objectsDropped: counter,
  ? objectsDroppedByPriority: counter-map<priority>,
  ? streamsReset: counter,
  ? subscriptions: uint,
  ? largestLocation: location,
  * ext-key => any,
}

inbound-track-set = {
  set-common<"inbound-track">,
  track-ref,
  ? sessionId: tstr,
  ? deliveryMode: delivery-mode,
  ? objectsReceived: counter,
  ? bytesReceived: counter,
  ? groupsReceived: counter,
  ? groupsCompleted: counter,
  ? objectsLost: counter,
  ? objectsLate: counter,
  ? duplicateCount: counter,
  ? streamsReset: counter,
  ? largestLocation: location,
  ? interarrival: histogram,
  ? latency: histogram,
  ? groupDuration: histogram,
  * ext-key => any,
}

subscription-set = {
  set-common<"subscription">,
  track-ref,
  ? sessionId: tstr,
  ? trackId: tstr,
  ? requestId: uint,
  ? state: "pending" / "active" / "done" / "error",
  ? paused: bool,
  ? priority: priority,
  ? groupOrder: "ascending" / "descending",
  ? responseTime: histogram,
  ? firstObjectTime: seconds,
  ? totalPauseTime: seconds,
  ? repairRequestCount: counter,
  ? errorCode: uint,               ; with "ended" only
  ? reason: tstr,                  ; with "ended" only
  * $$subscription-members,
  * ext-key => any,
}

media-kind = "audio" / "video" / tstr

media-source-set = {
  set-common<"media-source">,
  ? trackId: tstr,
  ? kind: media-kind,
  ? codec: tstr,
  ? bitrate: bps,
  ? framesEncoded: counter,
  ? keyFramesEncoded: counter,
  ? framesPerSecond: number,
  ? keyFrameInterval: seconds,
  ? frameWidth: uint,
  ? frameHeight: uint,
  ? totalEncodeTime: seconds,
  * ext-key => any,
}

inbound-media-set = {
  set-common<"inbound-media">,
  ? trackId: tstr,
  ? kind: media-kind,
  ? codec: tstr,
  ? bitrate: bps,
  ? framesReceived: counter,
  ? framesDecoded: counter,
  ? keyFramesDecoded: counter,
  ? framesDropped: counter,
  ? framesPerSecond: number,
  ? totalDecodeTime: seconds,
  ? decodeQueue: uint,
  ? renderInterval: histogram,
  ? jitter: seconds,
  ? frameWidth: uint,
  ? frameHeight: uint,
  ? concealedSamples: counter,
  * ext-key => any,
}

playback-set = {
  set-common<"playback">,
  ? trackIds: [* tstr],
  ? renderGroup: uint,
  ? state: "startup" / "playing" / "paused" / "stalled" / "ended",
  ? startupTime: seconds,
  ? bufferLevel: seconds,
  ? targetLatency: seconds,
  ? liveLatency: seconds,
  ? deadline: seconds,
  ? stallCount: counter,
  ? totalStallTime: seconds,
  ? pauseCount: counter,
  ? totalPauseTime: seconds,
  ? objectsNotRendered: counter,
  ? switchCount: counter,
  * ext-key => any,
}

environment-set = {
  set-common<"environment">,
  ? visible: bool,
  ? networkType: "ethernet" / "wifi" / "cellular" / "other",
  ? downlinkEstimate: bps,
  ? networkRttEstimate: seconds,
  ? saveData: bool,
  ? cpuPressure: "nominal" / "fair" / "serious" / "critical",
  ? totalBlockedTime: seconds,
  * ext-key => any,
}

extension-set = {
  set-common<ext-key>,
  * tstr => any,
}
~~~
{: title="Metric Report CDDL"}

The following group adds the fields of {{catalog}} to an MSF track object:

~~~ cddl
analytics-track-fields = (
  ? metricSets: [+ tstr],
  ? reportInterval: uint,   ; milliseconds
  ? deltaReports: bool,
)
~~~
{: title="Catalog Fields CDDL"}

# Open Issues
{:removeinrfc="true"}

The following questions are open for discussion:

1. Which metric sets and members belong in a base set that all reporters are
   expected to support?
2. Should a future binary encoding use the numeric identifiers of the registry
   as map keys, which reduces size but makes its keys differ from the JSON
   names, or should it keep the JSON names?
3. Should histograms and counters support delta temporality in addition to
   cumulative temporality?
4. MSF lists packaging values in a table without a registry, and its
   `moqmetrics` value refers to {{MOQMETRICS}}. This document keeps the distinct
   `moqanalytics` packaging value, because analytics delivery is optional and
   can be enabled independently of that document, but `moqanalytics` does not
   appear in the MSF table. Should MSF establish a packaging registry, in which
   this document registers `moqanalytics`, or should MSF generalize its table to
   admit values defined by other documents?
5. Should a catalog be able to request, or forbid, aggregation of its analytics
   at relays?
6. How should track namespaces, which are tuples of byte strings in {{MOQT}}, be
   represented when they are not valid text?
7. Which members of the feedback reports in {{MOQFEEDBACK}} should be aligned
   with members defined here?
8. What clock synchronization should be assumed for `latency` and
   `liveLatency`? The session-level analytics track lets a client estimate the
   clock of its server ({{server-reports}}), but these members need the clock of
   the publisher.
9. Should an aggregator also report a distribution for gauges that it samples
   repeatedly, such as `bufferLevel` or `availableBitrate`, or is a merged
   gauge sufficient for a collector that also receives the unaggregated sets?
10. Should a report request carry further information about the hop, such as the name or
    region of the edge relay, or a sampling rate? The session UID already lets
    the operator find its own records of the session, and a server samples by
    asking for reports on some sessions only.
11. Should an endpoint be able to start its session-level analytics track with
    PUBLISH, so that a client can offer its reports without waiting for the
    server's SUBSCRIBE? {{MOQT}} passes a PUBLISH for an unrecognized
    session-level track to the application, which then has to handle it.

# Acknowledgments
{:numbered="false"}

This document has benefited from the work of Altanai Bisht, the OpenMOQ team, and the
participants in the MOQ working group.
