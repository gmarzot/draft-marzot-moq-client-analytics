---
title: "Metrics and Analytics Delivery for Media over QUIC Transport"
abbrev: "MoQT Analytics"
category: std

docname: draft-marzot-moq-analytics-latest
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
 - QoE
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/moq/"
  github: "gmarzot/draft-marzot-moq-client-analytics"
  latest: "https://gmarzot.github.io/draft-marzot-moq-client-analytics/draft-marzot-moq-analytics.html"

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
  MOQ-QLOG: I-D.pardue-moq-qlog-moq-events
  SECURE-OBJECTS: I-D.ietf-moq-secure-objects
  QLOG: I-D.ietf-quic-qlog-main-schema
  CBOR: RFC8949
  RFC9000:
  RFC9254:
  WEBRTC-STATS:
    title: "Identifiers for WebRTC's Statistics API"
    target: https://www.w3.org/TR/webrtc-stats/
    author:
      org: W3C
    date: false
  CMCD:
    title: "Web Application Video Ecosystem - Common Media Client Data"
    target: https://github.com/cta-wave/common-media-client-data
    author:
      org: Consumer Technology Association
    seriesinfo:
      CTA: "5004"
    date: false
  CMSD:
    title: "Web Application Video Ecosystem - Common Media Server Data"
    target: https://github.com/cta-wave/common-media-server-data
    author:
      org: Consumer Technology Association
    seriesinfo:
      CTA: "5006"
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
    title: "Relay Analytics and Diagnostics for Media over QUIC Transport (MOQT)"
    target: https://github.com/altanai/draft-altanai-moq-relay-diagnostics
    author:
      -
        name: Altanai Bisht
      -
        name: Giovanni Marzot
    date: false
  WEBTRANSPORT-API:
    title: "WebTransport"
    target: https://www.w3.org/TR/webtransport/
    author:
      org: W3C
    date: false
  PROTOBUF:
    title: "Protocol Buffers"
    target: https://protobuf.dev/
    author:
      org: Google
    date: false

--- abstract

Media over QUIC Transport (MoQT) deployments need metrics that can be
interpreted consistently across publishers, subscribers, relays, and
collectors, and a way to deliver those metrics without a separate monitoring
transport.

This document defines a set of MoQT metric sets, modeled on WebRTC statistics:
typed groups of optional, camelCase members describing sessions, transports,
tracks, subscriptions, media pipelines, playback, and relays. It defines a
Metric Report that carries metric sets, specified in CDDL as a data model that
is independent of encoding, with JSON as its defined encoding and a mechanism
for adding others. It also defines how
Metric Reports are delivered as objects on MoQT analytics tracks, either to an
endpoint directed by an MSF or CMSF catalog or to a collector configured by the
reporter. It describes reverse-path delivery, in which a relay operated by or on
behalf of the publisher acts as a first-hop collection point that can aggregate
reports and correlate them with its own measurements, and it defines a
session identifier, which the server of a MoQT session assigns and sends in
SETUP, that allows reports from subscribers, relays, and publishers to be
combined at any collection point.

--- middle

# Introduction

MoQT {{MOQT}} is a media-agnostic publish/subscribe protocol running over QUIC
and WebTransport. It exposes protocol events and delivery coordinates, such as
sessions, requests, namespaces, tracks, groups, and objects, that are useful for
operational measurement. A deployment may also have a media pipeline that
exposes codec, frame, buffer, and playback statistics.

These measurements are currently difficult to combine. One implementation may
expose subscription counters, another may expose QUIC recovery state, and a
media endpoint may expose WebRTC statistics {{WEBRTC-STATS}}. The same concept
may have different names, units, and aggregation rules. A relay operator
therefore cannot reliably compare a publisher's observations with a subscriber's
observations or correlate them with relay and transport events.

MSF {{MSF}} allows a catalog to declare publish tracks to which a subscriber
sends metrics. MSF currently pairs those tracks with the generic payload of
{{MOQMETRICS}}, which carries one named gauge or counter per object and does not
define what any metric means. This document does not use or depend on that
payload. It defines MoQT-specific metrics, a report format suited to them, and
how reports are delivered and combined.

## Overview

This document defines three things:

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
  between them.

Correlation ({{correlation}}):
: Means of combining metric sets from subscribers, relays, and publishers that
  describe the same MoQT session.

The metric sets are useful independently of the delivery mechanism. An
implementation can also export them to OpenMetrics {{OPENMETRICS}} or
OpenTelemetry {{OTEL}} using the naming rule in {{export}}.

## Non-Goals

This document does not define a universal playback model, a replacement for
QUIC congestion-control feedback, or per-object delivery feedback such as that
defined in {{MOQFEEDBACK}}. It does not require a node to report every metric
set or member.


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
  reporter uses for media, so that the first collection point is the relay at
  the other end of that session.

Session UID:
: A value that the server of a MoQT session assigns and sends to the client in
  SETUP ({{session-uid}}), which both endpoints report so that their metric sets
  for that session can be combined.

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
: A cumulative count per key. Keys are unsigned integers or text strings and
  each appears at most once. Counts are cumulative over the lifetime of the
  metric set, and a key is present only if its count is non-zero. A counter
  map is reset only with the `id` of its metric set.

Gauge:
: A value sampled at the metric set's timestamp that may increase or decrease.
  A gauge may also report a high-water mark, such as the largest location sent.

Histogram:
: A distribution of observations made over the lifetime of the metric set; see
  {{histograms}}.

Attribute:
: A descriptive value, such as a codec string or a state, that is not a
  measurement.

A Gauge definition MAY state how the member combines when metric sets are
aggregated ({{aggregation}}), as one of `sum`, `mean`, `min`, `max`, or `none`.
A gauge that does not state a rule uses `mean`.

Durations are expressed in seconds, bitrates in bits per second, and sizes in
bytes. Timestamps are expressed in milliseconds since the Unix epoch,
consistent with the MSF catalog.

## Optionality {#optionality}

Every member of a metric set other than `type`, `id`, and `timestamp` is
OPTIONAL. A reporter MUST omit a member that it cannot measure or derive as
defined, rather than reporting zero or a placeholder value. A collector MUST
interpret an absent member as "not reported", not as zero.

## Lifetime and Resets

A metric set describes an entity, such as a transport or a track, for as long
as that entity exists at the reporter. Counters and histograms accumulate from
the time the reporter first creates the metric set. The `id` of a metric set
MUST remain stable for its lifetime, and a reporter MUST use a new `id` whenever
the counters of a metric set are reset, for example after a process restart. A
collector can therefore treat a change of `id` as a counter reset.

## Identifiers and Cardinality {#cardinality}

Metric sets refer to one another by `id`, for example an `inbound-track` set
names its session in `sessionId`. These identifiers are scoped to the reporter
and are not meaningful to other nodes.

The principal operational scope is normally the track. Group and object
identifiers are useful for local correlation and debugging, but are not
suitable as dimensions of a time series. Reporters SHOULD aggregate group- and
object-level observations into counters or histograms, as the metric sets in
this document do. A `userId` ({{report}}) is likewise not suitable as a
dimension of a time series.

Track namespaces and track names can reveal content and viewing behavior, and
can have high cardinality across a deployment. A reporter MAY omit `namespace`
and `trackName` and identify a track only by the `id` of its metric set when the
collector already knows the association, or when policy does not permit
reporting the names.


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
  milliseconds since the Unix epoch.

`sources`:
: Attribute. Present only in an aggregated metric set ({{aggregation}}), where
  it gives the number of metric sets that were combined.

`observer`:
: Attribute. `self`, or `peer` for a metric set that the reporter received from the
  other endpoint of a session and passes on ({{passing-on}}). An absent member means
  `self`.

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
: Attribute. The negotiated MoQT version.

`binding`:
: Attribute. `quic` or `webtransport`.

`state`:
: Attribute. One of `connecting`, `established`, `draining`, or `closed`.

`setupTime`:
: Gauge, seconds. Time from the start of the connection to completion of the
  MoQT session setup.

`goawaysReceived`:
: Counter. GOAWAY messages received.

`sessionUid`:
: Attribute. The session UID of the session ({{session-uid}}), as 16 lowercase
  hexadecimal digits.

`sessionReference`:
: Attribute. The reference that a relay assigned to the session and made known to
  its peer, as defined in {{RELAY-ANALYTICS}}.

`peerReporterId`:
: Attribute. The reporter `id` of the peer, when known, for example from an
  analytics track that the peer publishes on this session.

## requests

A `requests` set summarizes requests of one kind on one session, or across the
reporter when `sessionId` is absent.

`kind`:
: Attribute, required. One of `subscribe`, `fetch`, `publish`,
  `publish-namespace`, `subscribe-namespace`, `track-status`, or a request kind
  defined by an extension to {{MOQT}}.

`sessionId`:
: Attribute. The `id` of the `session` set.

`sent`:
: Counter. Requests sent.

`received`:
: Counter. Requests received.

`succeeded`:
: Counter. Requests that completed successfully.

`failed`:
: Counter. Requests that ended in an error.

`active`:
: Gauge. Requests currently in progress. Aggregated with `sum`.

`responseTime`:
: Histogram, seconds. Time from sending a request to receiving its response.

`errorCodes`:
: Counter map, keyed by error code. Each entry gives a MoQ REQUEST_ERROR code
  and the cumulative number of failed requests that ended with that code. A
  code MUST NOT appear more than once, and entries MUST be ordered by
  ascending code. A code is present only if at least one request failed with
  it. The sum of the counts SHOULD equal `failed` when both members are
  present.

## transport

A `transport` set describes the QUIC connection {{RFC9000}} underlying a
session. The RTT members have the meanings defined in {{RFC9002, Section 5}}.

Loss and congestion are known to the sender of the affected packets. In the
`transport` set of a subscriber, these members describe what the subscriber sends,
such as requests and acknowledgments, and not the media that it receives. For the
media, they are in the `transport` set of the relay or publisher that sends it.

An application in a web browser can measure only some of these members, and in
some browsers none; see {{webtransport-stats}}.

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

`cwnd`:
: Gauge, bytes. The congestion window.

`bytesInFlight`:
: Gauge, bytes. Bytes sent but not yet acknowledged or declared lost.

`availableBitrate`:
: Gauge, bits per second. The sending rate the congestion controller estimates
  is available.

`cwndBlockedTime`:
: Counter, seconds. Time during which sending was blocked by congestion control.

`flowBlockedTime`:
: Counter, seconds. Time during which sending was blocked by flow control.

`streamsOpened`:
: Counter. Streams opened.

`streamsActive`:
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
: Attribute. `subgroup`, `datagram`, or `mixed`.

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
: Counter. Objects received.

`bytesReceived`:
: Counter, bytes. Object payload bytes received.

`groupsReceived`:
: Counter. Groups for which at least one object was received.

`groupsCompleted`:
: Counter. Groups received in full, as determined by the end of each group.

`objectsLost`:
: Counter. Objects determined not to have been received. A reporter MUST NOT
  count an object as lost only because it has not yet arrived.

`objectsLate`:
: Counter. Objects received after an application-defined deadline.

`duplicates`:
: Counter. Objects received more than once.

`streamsReset`:
: Counter. Streams for this track reset by the sender.

`largestLocation`:
: Gauge. The largest group and object received. Aggregated with `max`,
  comparing group first and then object.

`interarrival`:
: Histogram, seconds. Time between consecutive received objects.

`latency`:
: Histogram, seconds. Time from object creation to receipt. This member
  requires a creation timestamp and a clock synchronized with the sender.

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

`forward`:
: Attribute. The forward state of the subscription.

`priority`:
: Attribute, 0 to 255. The SUBSCRIBER_PRIORITY of the subscription request,
  where a lower value is a higher priority ({{MOQT}}).

`groupOrder`:
: Attribute. `ascending` or `descending`.

`responseTime`:
: Histogram, seconds. Time from sending the subscription request to receiving
  its response.

`repairRequests`:
: Counter. FETCH requests issued to recover objects missing from this
  subscription.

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

`width`, `height`:
: Gauge, pixels. The encoded frame dimensions. Aggregated with `max`.

`totalEncodeTime`:
: Counter, seconds. Time spent encoding.

## inbound-media

An `inbound-media` set describes the input to a decoder at a subscriber. Where a
member shares a name with a member of the WebRTC `inbound-rtp` statistics
{{WEBRTC-STATS}}, it has the same definition.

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
: Gauge, seconds. Variation in media arrival time, as defined by the media
  pipeline. This is distinct from the `interarrival` histogram of the
  `inbound-track` set.

`width`, `height`:
: Gauge, pixels. The decoded frame dimensions. Aggregated with `max`.

`concealedSamples`:
: Counter. Audio samples concealed.

## playback

A `playback` set describes the playback of one or more tracks at a
subscriber. All of its members require a playback model.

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
: Gauge, seconds. The latency the player is attempting to maintain.

`liveLatency`:
: Gauge, seconds. Time between the creation of the media being rendered and its
  rendering. This member requires a clock synchronized with the publisher.

`deadline`:
: Gauge, seconds. Time remaining until the next object must be available to
  avoid a stall.

`stallCount`:
: Counter. Playback stalls after startup.

`totalStallTime`:
: Counter, seconds. Time spent stalled after startup.

`pauseCount`:
: Counter. Times that playback was paused after startup.

`totalPauseTime`:
: Counter, seconds. Time spent paused after startup. This time is not included
  in `totalStallTime`.

`nonRendered`:
: Counter. Objects received but not rendered, for example because they arrived
  after their playback time.

`switches`:
: Counter. Switches between tracks in an alternate group.

## environment

An `environment` set describes conditions at the reporter that can affect playback
or encoding without being part of either. Platforms differ in what they let an
application observe, and a reporter includes what its platform offers.

`visible`:
: Attribute, boolean. Whether the application is visible to the user. Browsers limit
  the work of pages that are not.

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
  increasing load on the device.

`blockedTime`:
: Counter, seconds. Time during which the application could not respond because of
  tasks that each ran for 50 milliseconds or longer.

## Histograms {#histograms}

A histogram member is a map with the following fields:

* `count`: the number of observations;
* `sum`: the sum of the observations;
* `min` and `max`: OPTIONAL minimum and maximum observations;
* `bounds`: an OPTIONAL list of ascending bucket upper bounds; and
* `counts`: the number of observations in each bucket, with one more entry than
  `bounds`. The last entry counts observations greater than the last bound.

This is the explicit bucket histogram of {{OTEL}}. Bucket bounds are chosen by
the reporter unless a catalog or profile specifies them.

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
: The version of this format. For this document, `draft-01`.

`reporter`:
: A map containing the reporter `id`. A relay ({{MOQT}}) also includes `relay`
  with the value `true`. The reporter's role in each session, and whether it
  publishes or subscribes to each track, are given by its metric sets ({{sets}}).
  The map MAY also contain a `userId`, an opaque identifier
  of the user that the application supplies, for example from the accounts of
  its service. How a `userId` is assigned and how long it persists are outside
  the scope of this document. It MAY also contain the `client` and `location`
  maps described in {{client}}.

`generatedAt`:
: The time the report was generated, in milliseconds since the Unix epoch.

`sequence`:
: OPTIONAL. A number that increases by one with each report from the reporter,
  allowing a collector to detect missing reports.

`sets`:
: A list of metric sets.

A reporter SHOULD include in each report every metric set that has changed since
the previous report. Because counters are cumulative, a lost report reduces the
time resolution of the data but does not lose counts.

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
  data model as map keys and matches the encoding of the MSF catalog.

Reporters and collectors MUST implement the JSON encoding, so that any reporter
can deliver reports to any collector, and it is the one an operator is most
likely to have tooling for. Report frequency and report size are
deployment-specific, and a binary encoding may be preferable where reports are
frequent or share capacity with media. This document therefore treats the data
model as independent of encoding and reserves the means to add one: an
additional encoding is identified by its own media type, represents the same
data model, and is used only when a catalog ({{catalog}}) or local
configuration ({{configured}}) selects it.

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

A binary encoding should be self-describing, as CBOR {{CBOR}} is, rather than
dependent on a schema such as Protocol Buffers {{PROTOBUF}}. A receiver can
decode, log, forward, and convert members that it does not understand,
including extension members, without a schema. A schema-dependent format can
skip unknown fields, but cannot interpret them without the schema that defines
them. Because every encoding represents the same data model, a relay or
collector can convert reports from one encoding to another without loss. This
separation of data model and encoding follows qlog {{QLOG}}, whose CDDL schemas
are independent of serialization format, and YANG-CBOR {{RFC9254}}, which can
identify the nodes of a YANG data model by numeric identifiers instead of
names.

## Example {#example}

The following JSON Metric Report contains three metric sets from an endpoint
that receives and plays one track:

~~~ json
{
  "version": "draft-01",
  "reporter": { "id": "c7f3a1" },
  "generatedAt": 1790438400250,
  "sequence": 42,
  "sets": [
    {
      "type": "transport",
      "id": "T1",
      "timestamp": 1790438400200,
      "bytesReceived": 48213377,
      "packetsLost": 112,
      "smoothedRtt": 0.031,
      "availableBitrate": 1800000
    },
    {
      "type": "inbound-track",
      "id": "IT1",
      "timestamp": 1790438400200,
      "trackName": "video",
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
      "type": "playback",
      "id": "P1",
      "timestamp": 1790438400200,
      "trackIds": ["IT1"],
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

A reporter delivers Metric Reports by publishing them as objects on an
analytics track. Analytics tracks are ordinary MoQT tracks, so subscription,
relay forwarding, caching, and FETCH all follow {{MOQT}}. No report-level
routing fields are needed.

Analytics tracks map Metric Reports onto MoQT objects as follows:

* Each group carries the reports generated at one time. The Group ID SHOULD be
  the `generatedAt` value of the reports in the group, consistent with the MSF
  metrics track. Group IDs MUST increase.
* Each object carries exactly one complete Metric Report. A reporter MAY split
  the metric sets generated at one time across several objects in the same
  group, for example to limit object size. Each such object MUST be a complete
  Metric Report that can be decoded independently.
* The encoding is identified by the catalog ({{catalog}}) or by configuration
  ({{configured}}). All objects on a track use the same encoding.

Analytics are usually less urgent than media. A reporter SHOULD assign analytics
tracks a publisher priority that schedules media objects ahead of analytics
objects on the same session, so that analytics use capacity that media leaves
unused. A reporter MAY use the delivery timeout mechanism of {{MOQT}} to discard
reports that are no longer timely, and MAY send small reports as datagrams.

When MSF is in use, a reporter MAY compress objects using the compression
signaling defined in {{MSF}}.

## Collection Points {#collection-points}

A reporter publishes its analytics track to a collection point. The collection
point can be the edge relay to which the reporter is connected, a relay further
upstream, an origin, or a dedicated collector. The analytics track format
({{analytics-tracks}}), the Metric Report ({{report}}), and correlation
({{correlation}}) are the same at every collection point. Only the endpoint
differs, and it is selected by the catalog ({{catalog}}), by configuration
({{configured}}), or by redirection ({{redirection}}).

## Reverse-Path Delivery {#reverse-path}

In reverse-path delivery, a reporter publishes its analytics track on the same
MoQT session that it uses for media. For a subscriber, reports then travel
toward the publisher along the reverse of the media delivery path, and the first
collection point is the edge relay that serves the subscriber. For a publisher,
the first collection point is the relay that receives its media.

The edge relay is often the best first-hop collection point. It already
terminates the reporter's session, so it can combine the reporter's metric sets
with its own measurements of that session without any additional signaling
({{correlation}}). It can also aggregate reports from many reporters before
sending them upstream, which reduces the volume of analytics leaving the edge.

These benefits depend on the relay being trusted with the reports. A relay MUST
NOT read, aggregate, or export the Metric Reports of other reporters unless it is
operated by, or on behalf of, the party that requested them, for example the
service provider that publishes the content or a provider that collects metrics
on that publisher's behalf. Other relays forward analytics tracks without
reading them.

A relay that receives an analytics track on the reverse path does one of the
following:

Forward:
: The relay forwards the analytics track like any other track, to collection
  points that subscribe to it ({{collector-subscription}}). Reports MAY be
  protected end to end using {{SECURE-OBJECTS}} so that the relay cannot read
  them.

Aggregate:
: The relay consumes the reports, combines them with its own metric sets, and
  publishes the result on its own analytics track ({{aggregation}}). The relay
  MAY also forward the original reports.

Redirect:
: The relay directs the reporter to another collection point
  ({{redirection}}).

When the edge relay is not operated by or on behalf of the party requesting
analytics, or is otherwise not a suitable collection point, the reporter
delivers its reports to another collection point, identified by a catalog
`connectionUri` or by configuration. The mechanisms in this document apply in
the same way, and are equally useful, at that collection point.

## Relay Aggregation {#aggregation}

A relay that is a collection point can combine metric sets of the same type from
several reporters, for example all `playback` sets for one track, into a single
metric set that it reports under its own reporter `id`. {{RELAY-ANALYTICS}} defines
how each value type is combined, and when a relay may do so. Each gauge is combined
by the rule that its definition states ({{types}}).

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
It does not resend reports that it has already delivered. A collector detects
any gap from the `sequence` field, and no counts are lost because counters are
cumulative. A collection point that redirects reporters is responsible for
ensuring that the target collection point accepts the reporters' authorization.

## Catalog-Directed Delivery {#catalog}

An MSF {{MSF}} or CMSF {{CMSF}} catalog requests analytics by declaring an
analytics track in its `publishTracks` array. The track object:

* MUST have a `packaging` value of `moqanalytics`;
* MUST have a `role` value of `metrics`;
* MUST have a `mimeType` value identifying the encoding ({{encodings}}); and
* MAY include the `connectionUri` and `token` fields defined by {{MSF}}, to
  direct reports to a collector other than the catalog's origin and to
  authorize publishing.

When `connectionUri` is absent, MSF specifies that the subscriber reuses the
session on which it received the catalog, which results in reverse-path
delivery ({{reverse-path}}).

Analytics are opt-in and are never enabled by default. A subscriber MUST NOT
publish an analytics track unless its configuration enables reporting, and a
catalog that declares such a track does not by itself enable it. Whether a
player reports analytics, and which metric sets it reports, are local
configuration ({{configured}}) and are not negotiated in the catalog.

This document defines two additional track object fields:

`metricSets`:
: An array of metric set types the subscriber is asked to report. A subscriber
  SHOULD report the requested sets that it can measure, and SHOULD NOT report
  other sets.

`reportInterval`:
: The requested time between reports, in integer milliseconds.

The `namespace` and `name` fields give the analytics track. The `namespace`
MAY contain the placeholder `%reporterId%`, which the subscriber replaces with
its reporter `id`.

A subscriber that does not support the encoding identified by `mimeType` MUST
NOT publish that analytics track.

A publish track object follows the same structure as any other track object, so
`isLive` is required ({{MSF}}). A catalog that omits it is invalid, and strict
parsers reject the whole catalog rather than the single track.

~~~ json
"publishTracks": [
  {
    "namespace": "analytics.example.com/v1/%reporterId%",
    "name": "qoe",
    "packaging": "moqanalytics",
    "isLive": true,
    "role": "metrics",
    "mimeType": "application/moq-analytics+json",
    "connectionUri": "moqt://collector.example.com:4443",
    "token": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9...",
    "metricSets": ["transport", "inbound-track", "playback"],
    "reportInterval": 2000
  }
]
~~~
{: title="Catalog Requesting Analytics"}

Because CMSF uses the MSF catalog, the same declaration applies to CMSF
catalogs. A catalog MAY declare several analytics tracks, for example one with
a short interval for QoE metrics and one with a long interval for transport
metrics.

## Reporter-Configured Delivery {#configured}

A reporter MAY be configured by its application or operator with a collector
endpoint, credentials, an analytics track, an encoding, metric sets, and a
reporting interval. The reporter establishes a MoQT session to the collector,
if needed, and publishes the analytics track as described in
{{analytics-tracks}}.

This mode supports deployments that do not use MSF, and lets publishers and
relays report to an operator's collector.

## Collector Subscription {#collector-subscription}

A reporter MAY publish its analytics track continuously within a namespace that
collection points can subscribe to. Collectors then subscribe only to
the reporters and tracks they need, and relays cache recent reports for later
retrieval with FETCH. This allows metrics to be pulled on demand rather than
pushed to every collector. Because analytics tracks from many reporters can
share a namespace, a collection point that subscribes to that namespace at an
upstream relay receives the analytics tracks forwarded by every relay below it.


# Combining Reports {#correlation}

Complete observability of a MoQT delivery combines metric sets from several
reporters. A subscriber observes playback and the last hop, each relay observes
its own sessions and cache, and a publisher observes encoding and the first
hop. Because all reporters use the same data model, a collector can combine
their metric sets, provided that it can determine which metric sets describe the
same MoQT session.

Both endpoints of a session can report a `session` set for it. Their metric sets
are joined in one of the following ways:

Implicit binding:
: When a reporter uses reverse-path delivery ({{reverse-path}}), the
  collection point at the other end of the session knows the session on which
  the reports arrive. It records the reporter's `id` in the `peerReporterId`
  member of its own `session` set, and an aggregating relay can combine the
  metric sets directly.

Session UID:
: When reports are delivered to another collection point, both endpoints report
  the session UID ({{session-uid}}) in the `sessionUid` member of their
  `session` sets, and a collector joins sets with equal values.

Session reference:
: A relay can assign a reference to the session and make it known to its peer, on
  the session-level track defined in {{RELAY-ANALYTICS}}. Both report it in the
  `sessionReference` member of their `session` sets, and a collector joins them in
  the same way. It can also tell the collector which relay served a client that
  reached it through a shared address.

A collection point that has none of these can only infer which metric sets belong
together, for example from the network address of the peer, the start of the
session, its tracks, and byte counts that grow alike. Several sessions of one
address are separate sessions. A collector SHOULD record that such a join is
inferred, and SHOULD NOT make it when more than one session fits.

A relay relates its downstream and upstream sessions through the tracks that it
forwards, as described by its `inbound-track` and `outbound-track` sets. A
collector can therefore follow a track from publisher to subscriber across the
correlated sessions along its path.

Joining metric sets by time also requires that reporters' clocks are
synchronized. Collectors SHOULD allow for clock differences between reporters
when combining their metric sets. A collector can estimate the difference for a
reporter by comparing `generatedAt` with the time at which its reports arrive.

## Passing On the Peer's Metric Sets {#passing-on}

An endpoint can receive metric sets about a session from the other endpoint of that
session, for example from a relay on the session-level track defined in
{{RELAY-ANALYTICS}}. It MAY include them in its own Metric Reports, so that a
collector without a connection to the peer receives both views of the session. A
reporter that does so:

* sets the `observer` member of each such metric set to `peer`;
* replaces its `id`, and the identifiers in it that refer to other metric sets, so
  that they are unique and consistent among its own; and
* leaves its other members, including `timestamp`, unchanged.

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

A client MUST NOT send the SESSION_UID Setup Option, and a server that receives
one ignores it.

Metric Reports carry the value as 16 lowercase hexadecimal digits rather than as
a JSON number, because some JSON implementations cannot represent every 64-bit
integer exactly. Random 64-bit values are enough to tell sessions apart where
reports are combined: a collision becomes likely only after billions of
sessions, and a join also matches the relay and the time of the session.

A client that receives the option SHOULD report its value in the `sessionUid`
member of its `session` set for the session, and the server reports the same
value in its own `session` set. A relay that is the client of an upstream relay
reports the value that the upstream relay sent for that session. Endpoints that
do not implement this document ignore the option, as {{MOQT}} requires for
unknown Setup Options.


# Export to Monitoring Systems {#export}

An implementation MAY export metric sets to OpenMetrics {{OPENMETRICS}},
OpenTelemetry {{OTEL}}, or another monitoring system. To keep metric names
consistent across implementations, an exported metric name SHOULD be formed by
joining the following with underscores:

1. the prefix `moq`;
2. the metric set type, with hyphens replaced by underscores;
3. the member name, converted from lowerCamelCase to lowercase words separated
   by underscores; and
4. for counters, the suffix `total`.

For example, `objectsLost` in an `inbound-track` set is exported as
`moq_inbound_track_objects_lost_total`. A counter map maps to one series per
key, with the key exported as a label named after the key field, for example
`moq_requests_error_codes_total{code="1"}`. Histograms map to explicit bucket
histograms. Identifying attributes such as `kind` or `trackName` MAY be exported
as labels, subject to the guidance in {{cardinality}}.

qlog {{MOQ-QLOG}} is better suited than metric sets for event traces and
protocol debugging. An implementation MAY correlate metric sets with qlog
events using a session identifier. Web browsers do not make qlog events available to
applications, so a subscriber in a browser cannot supply them. The qlog of the relay
or publisher at the other end of its session describes the same connection.


# Mappings from Existing Vocabularies

## WebRTC Statistics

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
* `frameWidth` and `frameHeight` correspond to `width` and `height`; and
* RTP `jitter` is not equivalent to object `interarrival` in an
  `inbound-track` set.

A MoQT implementation MUST NOT report a member derived from a WebRTC statistic
that it has not collected at the corresponding point.

## WebTransport Statistics {#webtransport-stats}

An application in a web browser obtains transport measurements from the `getStats()`
method of the WebTransport API {{WEBTRANSPORT-API}}. Not every browser implements the
method, and those that do can leave out members. A reporter includes the `transport`
members that it can derive, and omits the others or the whole set, as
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

Two statistics differ from members with the same name:

* `bytesSent` excludes framing and retransmissions, and corresponds to the member
  only together with `bytesSentOverhead`. A reporter that has only one of the two
  omits the member.
* `packetsLost` decreases when a packet that was declared lost arrives. A reporter
  MUST NOT report it as the member `packetsLost`, which is a counter, unless it
  accumulates the increases.

The API has no equivalent of `latestRtt`, `cwnd`, `bytesInFlight`,
`cwndBlockedTime`, `flowBlockedTime`, `streamsOpened`, `streamsActive`,
`datagramsSent`, and `datagramsReceived`. An application can count the streams and
datagrams that it uses itself. The remaining members are available only from the
other endpoint, whose `transport` set a reporter can pass on ({{passing-on}}).

## CMCD and CMSD

Common Media Client Data {{CMCD}} and Common Media Server Data {{CMSD}} carry
client and server delivery information in HTTP adaptive streaming. MoQT has no
HTTP requests or responses, so their keys are not carried directly. The
following correspondence is informative:

| Key | Concept | Member |
|---|---|---|
| CMCD `bl` | buffer length | `playback.bufferLevel` |
| CMCD `bs` | buffer starvation | `playback.stallCount` |
| CMCD `dl` | deadline | `playback.deadline` |
| CMCD `mtp` | measured throughput | `inbound-media.bitrate` |
| CMCD `su` | startup | `playback.state` |
| CMSD `etp` | estimated throughput | `transport.availableBitrate` |
| CMSD `rd` | response delay | `relay.processingTime` {{RELAY-ANALYTICS}} |
| CMSD `ht` | held time | `relay.heldTime` {{RELAY-ANALYTICS}} |
| CMSD `at` | availability time | `relay.availabilityTime` {{RELAY-ANALYTICS}} |
| CMSD `du` | duress | `relay.duress` {{RELAY-ANALYTICS}} |
{: title="CMCD and CMSD Correspondence"}

CMCD measured throughput is a client measurement of achieved throughput,
whereas CMSD estimated throughput is a server estimate. A CMSD maximum
suggested bitrate is a recommendation rather than a measurement and has no
corresponding member.


# Security Considerations

Metric Reports can influence operational decisions such as rate adaptation,
relay selection, and capacity planning, and are therefore targets for
spoofing, injection, and replay.

A Metric Report MUST NOT be assumed to be accurate merely because it arrived
over an authenticated MoQT session. A subscriber can report incorrect playback
state, and a relay can report incorrect operational state. Collectors SHOULD
treat reports as claims made by the named reporter.

A catalog that includes a `connectionUri` directs subscribers to connect to
another endpoint. A subscriber MUST NOT follow a `connectionUri` from a catalog
that it did not receive from an authenticated, authorized source, since
otherwise an attacker could direct subscribers to connect to arbitrary hosts.
Tokens in the catalog SHOULD be scoped to the analytics track and have a short
lifetime.

Collectors and relays SHOULD limit the size and rate of Metric Reports and the
number of distinct metric sets accepted from each reporter, to limit resource
exhaustion. Relays SHOULD apply the same authorization to analytics tracks as
to other tracks. When relays must not read analytics, the reporter can protect
objects end to end using {{SECURE-OBJECTS}}.

A relay that reads or aggregates the reports of other reporters learns their
contents, so relays are restricted to doing so only when operated by or on
behalf of the party that requested the reports ({{reverse-path}}). Aggregated
metric sets are claims by the aggregating relay, and collectors SHOULD weigh
them according to their trust in that relay. Metric sets with the `observer` `peer`
are claims of the reporter that passes them on, not of the peer.

A reporter follows a Redirect or GOAWAY only from the peer of an authenticated
MoQT session, as {{MOQT}} specifies. Redirection could otherwise be used to
divert reports to an unintended collector.


# Privacy Considerations

Metrics can reveal track names, viewing behavior, network characteristics,
device capabilities, and topology, and can be used to identify or track users.

A reporter `id` SHOULD NOT be derived from a stable hardware identifier, such as
a network interface hardware address, and subscribers SHOULD use a reporter `id`
that is not linkable across sessions unless the user has agreed otherwise.
Reporters SHOULD report track names only when they are needed
({{cardinality}}). Collectors SHOULD aggregate subscriber metrics where
individual detail is not needed, and SHOULD document retention policies for
subscriber metrics.

A `userId` ({{report}}) links a user's reports across sessions. A reporter MUST
NOT include one unless its application or configuration supplies it, and
collectors SHOULD treat it as personal data.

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
and out of logs that others can read. Aggregation at a relay ({{aggregation}})
can reduce the amount of per-subscriber data that leaves the edge.


# IANA Considerations {#iana}

This document requests that IANA register the following entry in the "Setup
Options" registry established by {{MOQT}}:

| Type | Name | Specification |
|---|---|---|
| TBD (even value) | SESSION_UID | {{session-uid}} |
{: title="Setup Option Registration"}

Until a value is assigned, experimental implementations use 0xA11C1C.

A future revision is expected to request:

* registration of the media type `application/moq-analytics+json`;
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
  sets: [* metric-set],
  * ext-key => any,
}

reporter = {
  id: tstr,
  ? relay: true,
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

; Extension keys are reverse domain names, e.g., "com.example.fooBar"
ext-key = tstr .regexp ext-re
ext-re = "[a-z0-9-]+([.][a-z0-9-]+)+[.][A-Za-z][A-Za-z0-9-]*"

timestamp = number   ; milliseconds since the Unix epoch
seconds = number     ; duration or cumulative time
counter = uint       ; cumulative over the lifetime of the set
bps = number         ; bits per second

histogram = {
  count: uint,
  sum: number,
  ? min: number,
  ? max: number,
  ? bounds: [* number],  ; ascending upper bounds
  ? counts: [* uint],    ; one more entry than bounds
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
)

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
  ? goawaysReceived: counter,
  ? sessionUid: tstr .regexp "[0-9a-f]{16}",
  ? peerReporterId: tstr,
  * $$session-members,
  * ext-key => any,
}

requests-set = {
  set-common<"requests">,
  kind: "subscribe" / "fetch" / "publish" / "publish-namespace" /
        "subscribe-namespace" / "track-status" / tstr,
  ? sessionId: tstr,
  ? sent: counter,
  ? received: counter,
  ? succeeded: counter,
  ? failed: counter,
  ? active: uint,
  ? responseTime: histogram,
  ? errorCodes: [* [code: uint, count: counter]],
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
  ? cwnd: uint,
  ? bytesInFlight: uint,
  ? availableBitrate: bps,
  ? cwndBlockedTime: seconds,
  ? flowBlockedTime: seconds,
  ? streamsOpened: counter,
  ? streamsActive: uint,
  ? datagramsSent: counter,
  ? datagramsReceived: counter,
  ? datagramsLost: counter,
  * ext-key => any,
}

delivery-mode = "subgroup" / "datagram" / "mixed"

priority-count = [priority: uint .le 255, count: counter]

outbound-track-set = {
  set-common<"outbound-track">,
  track-ref,
  ? sessionId: tstr,
  ? deliveryMode: delivery-mode,
  ? priority: uint .le 255,
  ? objectsSent: counter,
  ? objectsSentByPriority: [* priority-count],
  ? bytesSent: counter,
  ? groupsSent: counter,
  ? objectsDropped: counter,
  ? objectsDroppedByPriority: [* priority-count],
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
  ? duplicates: counter,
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
  ? forward: bool,
  ? priority: uint .le 255,
  ? groupOrder: "ascending" / "descending",
  ? responseTime: histogram,
  ? repairRequests: counter,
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
  ? width: uint,
  ? height: uint,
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
  ? width: uint,
  ? height: uint,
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
  ? nonRendered: counter,
  ? switches: counter,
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
  ? blockedTime: seconds,
  * ext-key => any,
}

extension-set = {
  set-common<ext-key>,
  * tstr => any,
}
~~~
{: title="Metric Report CDDL"}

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
   `liveLatency`?
9. Should an aggregator also report a distribution for gauges that it samples
   repeatedly, such as `bufferLevel` or `availableBitrate`, or is a merged
   gauge sufficient for a collector that also receives the unaggregated sets?

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
