# Changelog

## [0.4.1]

- **Stopping during a long upload no longer loses the calls waiting behind it.** They are saved, with the one being
  sent, and tried at the next start, where Broadcastify's own server still takes only recent ones (below). A call can be
  sent twice if the plugin ends just as the server takes it.
- A server that asks for a very long wait (`Retry-After`) no longer crashes the plugin: a day is the most it takes.
- **Failed uploads are tried again sooner**: after 3, 5, 10, 30 and 60 seconds, not 10 seconds, 1, 5 and 15 minutes.
  Broadcastify refuses a call whose details reach it more than 15 s after its end, so the later tries couldn't
  succeed, and the link it gives for the audio lasts about 3 minutes. Another upload server is still tried again after
  5 and 15 minutes more.
- **A call that is sure to be refused as too late isn't sent**: one more than 3 minutes old (saved when recording
  stopped, or held by a delay rule) fails at once, and says why. Only for Broadcastify's own server.
- **Private calls are no longer uploaded**, on any type of system. They went out with the called radio's ID as the
  talkgroup. Broadcastify turns away only those above 65535, so NXDN's all looked like a talkgroup's, as did DMR's and
  P25's to a lower ID, and it can't tell TETRA's, whose talkgroups and radio IDs are the same size. They are skipped now,
  as **unit-to-unit**. Needs the Trunk Recorder Pro release whose calls say `unit_to_unit`.
- Built with trunk-recorder-plugin 0.28.0. It works with the same Trunk Recorder Pro releases as 0.4.0.

## [0.4.0]

- **One server for each copy of the plugin.** A system can no longer set its own **Upload server**: a system
  that uploads to another server is another copy of the plugin (Trunk Recorder Pro's plugin copies,
  trunk-recorder-pro#434). **Send talker aliases** can still be set for a system; the API key and system ID
  stay per system and per site. The health reports go to the copy's server, set once at the top.
- Built with the trunk-recorder-plugin SDK 0.24.0. Needs the Trunk Recorder Pro release with plugin copies.

## [0.3.3]

- **A stalled upload no longer loses the call to a skew rejection.** Broadcastify rejects a call whose
  details reach it more than 15 s after the call ended (`REJECTED-CALL-SKEW`). The details POST now has a
  tight per-attempt budget (7 s, with a 5 s connect) and is retried at once on a transport failure, so a
  slow first try and its retry both still land inside that window. And when only the **audio push** fails —
  the common case, an object-store stall — the retry re-sends the audio to the presigned URL it already has
  (good for ~180 s) rather than POSTing the details afresh: a re-POST of a call now past 15 s would be
  rejected for skew even though its first POST was accepted.
- **A call's end time is carried to the millisecond**, so skew is judged on the real conclusion time
  rather than a whole second rounded off it.

## [0.3.2]

- Built with trunk-recorder-plugin 0.22.0, which tells a call's sites as its `copies`. A call heard on
  several sites, a site with its own Broadcastify settings among them, again goes to each site's
  settings. Needs Trunk Recorder Pro newer than v0.6.2; with v0.6.2 and earlier, such a call goes
  only to the settings of the site its copy was kept from (use 0.3.1).
- **TETRA sites' health reports are as complete as P25's** (SDK 0.21.1). With Trunk Recorder Pro after 0.6.2, a
  TETRA site's report has the share of its main carrier decoded (Broadcastify's **Control Channel On Air**), time
  without sync (**Sync Loss**), **Phase Error**, and the clock against the cell's network time. The plugin passes on
  what the recorder measures, so those come with the recorder; this build adds the calls' ACELP voice frames, which
  the earlier SDK left out.
- **One server written two ways is still one server.** Systems naming the same Broadcastify system ID
  send one health report between them (0.2.1), but only when their upload servers were written the
  same way: one with `http://` and another with `https://`, or the host in other letter case, made two
  reporters for one ID (two reports every interval, the same `seq`) and hid the several-sites warning.
  Servers are now compared as the endpoint they name; reports go to the `https` one.
- **Health reports say which plugin sent them.** Each report's `recorder` now carries `reporter`:
  `broadcastify` and this plugin's version (node health spec, 2026-11-28). The plugin updates apart from
  Trunk Recorder Pro and behaves differently from one version to the next, so Broadcastify couldn't tell
  from a report which plugin a node runs.

## [0.3.1]

- Built with trunk-recorder-plugin 0.20.0, so it keeps working when a later recorder adds a kind of system,
  a reason or a mode it doesn't know. Needs Trunk Recorder Pro newer than v0.5.3 (use 0.2.2
  with v0.5.3 and earlier).

## [0.3.0]

- **Calls Broadcastify turns away are counted as declined** (SDK 0.19.0). A call it answers
  `SKIPPED` (already received from another node, unit-to-unit, or any other `SKIPPED`) is shown
  as **Declined** on the plugin's card, apart from the calls the plugin skips itself (a talkgroup
  filter, encrypted, no audio). They still count as Broadcastify answering, as before.
- Built with trunk-recorder-plugin 0.19.0: needs Trunk Recorder Pro newer than v0.5.3 (use 0.2.2
  with v0.5.3 and earlier).

## [0.2.2]

- **Short, stable reasons for skipped and failed calls** (SDK 0.17.0). Trunk Recorder Pro after 0.5.1
  counts a plugin's calls by the reason it gives, on its card. A node whose calls another node on the
  same system already sends showed Sent 0, hundreds skipped and Broadcastify Calls "unknown", with
  nothing to say why. Now: `SKIPPED---ALREADY-RECEIVED-THIS-CALL` is **already received**,
  `Skip-Unit-To-Unit-*` **unit-to-unit**, a filtered talkgroup **talkgroup filter** (no longer with
  its number), and `REJECTED-CALL-SKEW-…` one reason whatever its seconds. The log says which talkgroup
  was filtered, and Broadcastify's whole skew answer. Calls Broadcastify
  skipped count as it answering, so Broadcastify Calls shows as up.

## [0.2.1]

- **A warning when one Broadcastify system ID covers several sites.** Broadcastify Calls records
  every call a system ID uploads as coming from the site it's registered to, so the other sites'
  calls were labeled as the wrong site. The plugin now says so (uploads go on as they are), in the
  log and as a notice on its card, under its status, until recording starts again (Trunk Recorder
  Pro after 0.5.0; 0.5.0 and earlier show it in the log only). It's checked at
  start (a system's ID with several sites that have none of their own, one ID on several site rows,
  one ID on several systems) and from the health reports, for sites that appear while recording.
  Each site gets its own ID in its row in the plugin's settings; more can be applied for at
  broadcastify.com/apply/calls.
- **One health report per system ID.** Sites of a system that name the same Broadcastify system ID
  (with no ID for the whole system, or each set to one) sent a report each, every interval, all as
  that ID; Broadcastify takes one per ID each interval and turned the rest away (`429`). They're
  now one report of all those sites. Two recorder systems on one ID are reported for the first.
  One ID given two API keys is said (reports use the first).
- No report with no time in it. A plugin (re)started while the recorder was already recording (its
  settings saved, say) sent a first report whose window began where it ended, which Broadcastify
  turned down (`400 window.end must be after window.start`). It now waits for the next totals.
- Built with trunk-recorder-plugin 0.16.0 (its notices).

## [0.2.0]

- **Health reports.** Every 5 minutes, at a random point of its own, each system ID tells
  Broadcastify how well this recorder hears it: control channel time decoding, messages decoded and
  lost, calls announced and why any weren't recorded, voice frames lost, radios' dropped samples and
  clipping. Broadcastify can then prefer the node hearing a system best, and tell a quiet node from
  a down one. On by default (**Send health reports**); they need Trunk Recorder Pro 0.3.9 or later,
  and back off to hourly, said once, while the server doesn't take them. A site that's a
  Broadcastify system of its own (its **Sites** settings) is reported to its own ID. They use
  trunk-recorder-plugin's `health` module and the `totals` topic. Pro 0.4.1 and earlier
  keep a plugin taking `totals` on for every system and site; later ones still turn it off for
  some. **Health report server**
  sends them elsewhere. Turning them off leaves uploads as they are, but Broadcastify then can't
  compare the node with others (it may get a lower priority or be left out) or tell you about
  problems with it: see the README's [Health reports](README.md#health-reports).
- Calls with no audio are no longer uploaded (the recorder keeps them when **Keep calls with no
  audio** is on). They are marked skipped.
- A busy Broadcastify (`429`/`503`) that says how long to wait (`Retry-After`) isn't sent the call
  again sooner, for uploads and health reports alike: they read its answers as every plugin now does
  (trunk-recorder-plugin's `Attempt::from_status`, `http::Failure`). Built with
  trunk-recorder-plugin 0.15.0.
- **Skip certificate checks** is set once, for every system: a system or site can't turn it on for itself.
  One set that way before is ignored.

## [0.1.8]

- Four uploads at once for each server, up from two. Every system sending to the same server shares
  them, and at a few thousand calls an hour two couldn't keep up, so calls waited and reached
  Broadcastify late.

## [0.1.7]

- **Talkgroups** is a menu on each system's card: **Every talkgroup**, **Only some** (with
  **Except these**) or **All but some**, each list shown when it applies. Lists take ranges
  (`1000-1099`) as well as numbers and patterns, separated by commas or spaces, and the plugin
  won't start with an entry that's none of them, saying which. **Breaking:** lists saved without a
  menu choice no longer apply, and Trunk Recorder's `broadcastifyAllow` / `broadcastifyDeny` names
  (and `…Whitelist` / `…Blacklist`) are no longer read: choose the menu on each system's card.
- Built with trunk-recorder-plugin 0.8.0 (its `Talkgroups`), for Trunk Recorder Pro v0.2.10.

## [0.1.6]

- Built with trunk-recorder-plugin 0.5.0, for Trunk Recorder Pro v0.2.0: systems are numbered
  from 0 there, conventional ones too, and the call record names every field the recorder writes
  (the call's length in ms is read from it directly).

## [0.1.5]

- A system's sites: Trunk Recorder Pro now has systems with several sites, and a
  call heard on more than one is saved once, saying which site it was kept
  from. A site that Broadcastify Calls knows as a system of its own can have
  its own system ID (and API key) under **Sites of their own**; its calls go
  there.
- Built with trunk-recorder-plugin 0.4.0.

## [0.1.4]

- A system can override the upload server, talker aliases and the certificate check; each server has its own upload queue, so one that's down doesn't hold up the others.
- Built with trunk-recorder-plugin 0.3.0.

## [0.1.3]

- A system whose API key or system ID Broadcastify turns down (`1 Invalid-API-Key`,
  `100 NO-API-KEY-SPECIFIED`, an unknown system, a key not allowed to upload it)
  fails its calls at once instead of retrying them for 20 minutes, and the
  plugin's status says which system's settings to check. Trunk Recorder retries
  these; a mistyped key looked like Broadcastify being down.

## [0.1.2]

- Knows systems by their short name (trunk-recorder-plugin 0.2.1).

## [0.1.1]

- The API key and System ID are marked as needed for each system, so the recorder shows which systems aren't set up for Broadcastify yet.
- Built with trunk-recorder-plugin 0.1.1.

## [0.1.0]

- Uploads recorded calls to Broadcastify Calls as Trunk Recorder's uploader
  does: the call JSON first, then the M4A to the address Broadcastify answers
  with.
- Sends call times that end when the call was saved, as Trunk Recorder does,
  so Broadcastify doesn't count the end of a call as lag.
- Talker aliases, talkgroup allow and deny lists (with `*` and `?`), and an
  option to skip certificate checks.
- Retries calls Broadcastify couldn't take after 10 s, 1 min, 5 min and
  15 min, and keeps calls still waiting when recording stops for the next start.
- Reads Trunk Recorder's setting names as well as its own.
