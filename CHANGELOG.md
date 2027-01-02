# Changelog

- 2027-01-02: Name the long-module exception the same way in every backend
  test, so lint no longer fails depending on the order of the files.

- 2027-01-01: Show the meeting and calendar icons of the public home page
  in the simpler drawings shared with Platform and Voice.

- 2026-12-01: Start the LiveKit recording template after a bounded connected
  fallback when no remote media track is subscribed, so concurrent meeting
  recordings cannot remain blocked waiting for the Egress start signal.

- 2026-11-29: Switch the workspace sidebar to Platform's light look: a
  near-white bar set off by a line, a soft blue current page, the dark logo
  and a white profile block.

- 2026-11-20: Select the exact retained metadata collector and LiveKit renderer
  OCI archives from protected run 44638484329 attempt 2, and refresh evidence
  by rescanning those immutable bytes instead of rebuilding drifting images.

- 2026-11-19: Select the exact protected Room Audio agents and backend
  candidates from develop run 44605214896 for production evidence, rejecting
  superseded candidate receipts.

- 2026-11-19: Patch the Meet agents runtime from an immutable current Debian
  snapshot before installing LiveKit dependencies, so inherited base packages
  cannot retain fixable high or critical vulnerabilities.

- 2026-11-19: Prepare a strictly read-only production evidence workflow for
  the selected Meet frontend and API images, with exact digest readback, fresh
  vulnerability scans and CycloneDX SBOMs. Image signatures remain explicitly
  unproven until Meet has an approved signature trust policy.

- 2026-11-18: Bind the selected Meet backend candidate exclusively to the
  zero-replica production worker-general workload with fresh read-only OCI and
  vulnerability evidence, without rebuilding or publishing it.

- 2026-11-18: Retain verified metadata collector and LiveKit renderer OCI
  archives for one day, bound to their receipt and graph for a later separately
  authorized digest-only production publication, using an explicit flat
  artifact layout and bounded streaming archive hashing.

- 2026-11-18: Bind Room Audio production scan validity to Trivy's signed
  database update window instead of an arbitrary database-age limit.

- 2026-11-18: Add a dedicated fail-closed LiveKit and Egress configuration
  renderer plus local production OCI evidence, without publishing or deploying
  the image.

- 2026-11-18: Produce fail-closed production evidence for the Room Audio
  metadata collector from its immutable source and dedicated Docker target,
  without publishing or deploying the image.

- 2026-11-14: Retry transient Mistral realtime tier refusals with bounded,
  track-scoped backoff so provider turnover does not terminate a meeting.

- 2026-11-13: Bound each Room Audio worker to an explicit room capacity so
  concurrent meetings are distributed across staging replicas before process
  scheduling can delay live or post-meeting audio.

- 2026-11-12: Stop requiring Tenant Core to echo the browser exchange session
  reference in partner host handoffs. Core returns a tenant-scoped opaque
  digest instead, so API-created meetings could never admit their host.

- 2026-11-12: Accept Tenant Core partner host handoffs up to the shared
  ten-minute contract ceiling. API-created meetings now let their host join
  instead of failing with "Ce lien d'hôte n'est plus disponible".

- 2026-11-11: Retry the exact persisted Room Audio source after bounded
  transient callback failures, while keeping permanent refusals fail-closed.
- 2026-11-11: Pin media CI jobs to Ubuntu 24.04 after the `ubuntu-latest`
  migration exposed unavailable Ubuntu 26.04 package mirrors.

- 2026-11-11: Add the visitor host result page `/compte-rendu`. The page reads
  the signed link from its fragment, clears it, and asks Tenant Core through a
  same-origin relay that keeps every refusal opaque and the link out of
  referrers, indexes and caches. It reuses the meeting history detail layout
  (date, pill tabs, summary rubrics, coloured transcript, copy and download)
  under a public header with login, without reading the visitor's session.

- 2026-11-10: Publish every Room Audio post-processing intent with the
  deterministic canonical source identity so broker retries cannot create a
  second technical run identity.

- 2026-11-10: Canonicalize Unicode participant labels identically in Meet and
  Tenant Core so accepted Room Audio tracks do not fail receipt verification.

- 2026-11-10: Align Meet's Room Audio receiver with Tenant Core authority v3
  so participant-labelled tracks reach live and post-meeting workers.

- 2026-11-09: Bind post-meeting speaker evidence directly to the Room Audio
  source so final transcripts no longer depend on cancelled legacy recordings.

- 2026-11-09: Keep the live transcript pinned to its latest message and
  preserve participant names in the final Room Audio transcript.

- 2026-11-09: Preserve live microphone sessions across conversational pauses
  and retry post-meeting ASR while its bounded finance window is closed.

- 2026-11-09: Accept canonical Room Audio transcript citations in the meeting
  assistant and note enrichment API and browser, so successful AI proposals
  remain readable without replacing the user's original notes.

- 2026-11-08: Keep one live transcript bubble when the same participant
  resumes through a renewed technical identity.

- 2026-11-08: Preserve every active microphone during live provider session
  turnover by reserving bounded capacity for draining predecessors.

- 2026-11-08: Keep a live transcript speaker in the same bubble when their
  underlying microphone track is renewed before another participant speaks.

- 2026-11-08: Keep one live transcript bubble across a participant's pauses,
  use paragraphs for long pauses, and start a new bubble after another speaker
  establishes the floor without fragmenting overlapping microphones.

- 2026-11-08: Keep one live transcript bubble across normal provider speech
  window restarts, and show the meeting assistant as preparing while final
  meeting processing is still running.

- 2026-11-07: Group interleaved live transcript fragments into readable
  speaker turns and replace provisional post-meeting states with identified
  Room Audio transcript and summary artifacts.

- 2026-11-06: Expose the live Room Audio worker identity to authenticated
  clients so transcript streams retain their exact trusted sender.

- 2026-11-06: Accept the active-track live Room Audio start contract in the
  Meet dispatcher so the per-microphone workers can start before ASR.

- 2026-11-06: Bind live Room Audio transcription to each admitted microphone
  track before ASR so overlapping speakers retain their exact identities.

- 2026-11-05: Keep a live speaker turn on its original Room Audio stream
  until true room silence so delayed overlap phrases never mix participant
  identities.

- 2026-11-05: Clear a previously resolved Room Audio speaker when the next
  live window contains only overlapping or unknown microphone sources.

- 2026-11-05: Attribute mixed Room Audio live transcript fragments to a
  clearly dominant participant microphone while keeping ambiguous speech
  labeled as meeting audio.

- 2026-11-05: Allow Meet to deliver Room Audio sources through the canonical
  Tenant Core service name after the staging service rename.

- 2026-11-04: Log bounded Room Audio admission refusal metadata so staging
  failures identify the failing boundary without exposing meeting content.

- 2026-11-04: Retry transient Room Audio live-admission failures with one
  bounded Celery chain so deferred microphone epochs cannot remain stranded.

- 2026-11-04: Accept monotonic Room Audio authority renewals so a pending
  worker delivery can recover without weakening immutable track bindings.

- 2026-11-02: Remove the final native-admission Helm worker now that Room Audio
  admission has no producer or consumer for its legacy Celery queue.

- 2026-11-02: Remove obsolete native-ASR deployment policies and align
  staging OIDC validation with the canonical Room Audio workloads.

- 2026-11-01: Make Room Audio admission the only transcribed-meeting path,
  remove the native pre-entry feature flag and legacy epoch admission fields,
  and bind Meet to the explicit Room Audio Core endpoints.

- 2026-11-01: Move durable Room Audio source delivery and ASR onto their own
  processing task module and queue so the mixed-audio pipeline no longer
  depends on the legacy native-capture worker.

- 2026-11-01: Emit content-free Mistral transport counters so staging can
  distinguish provider-input continuity from stalled provider output.

- 2026-11-01: Emit periodic content-free live mixer counters so staging can
  distinguish missing participant audio from downstream ASR failures.

- 2026-11-01: Send Mistral realtime PCM in documented 100 ms chunks while
  preserving the final partial chunk at meeting end.

- 2026-11-01: Retry eligible mixed room-audio ASR sources from the durable
  native reconciler so a lost or disabled initial Celery dispatch cannot leave
  post-meeting transcription stuck indefinitely.

- 2026-11-01: Prioritize captures whose retention window is still valid so
  expired backlog cannot starve fresh post-meeting transcription.

- 2026-10-31: Accept Core's verified historical room-audio result reference
  when recovering a successful upload whose response was lost.

- 2026-10-31: Keep post-meeting room-audio result uploads idempotent when a
  successful Core response is lost and the worker retries the same attempt.

- 2026-10-31: Dispatch post-meeting ASR for the exact room-audio source just
  delivered instead of waking an older backlog entry.

- 2026-10-31: Label mixed room audio consistently in both transcript panels
  and overlaid captions.

- 2026-10-31: Keep the meeting-audio label authoritative when the mixed track
  also resolves to a technical participant identity.

- 2026-10-31: Label unattributed mixed room-audio transcript segments as
  meeting audio instead of an unknown participant.

- 2026-10-31: Fall back to selection-based clipboard copying when browser
  clipboard permissions block guest invitation sharing.

- 2026-10-30: Fix room-audio ASR reads for opaque run-derived object keys while
  preserving namespace, size, metadata and byte-digest verification.

- Upgrade `joserfc` to 1.7.7 to clear CVE-2026-119283 from the backend
  candidate image.

- Read each retained room-audio object from Meet private storage and verify its
  published size and SHA-256 before sending it under the Core-signed ASR grant.

- Route mixed room-audio transcription only through its dedicated ASR gateway,
  keeping native and post-meeting gateway traffic isolated.

- Deliver each verified mixed room-audio source through a durable, retriable
  post-meeting ASR outbox without inventing participant recording identities.

- Finalize room-audio artifacts immediately when LiveKit permanently closes
  a room instead of waiting for an empty-room timer the job cannot outlive.

- Preserve the post room-audio worker through room-empty grace, artifact
  upload and Core publication instead of ending it after ten seconds.

- Log only content-free room-audio authority acceptance and final mixer
  counters so staging can prove authorization lifetime without exposing room,
  participant, transcript or credential data.

- Separate the 30-second signed transport envelope from the bounded
  room-audio track authorization lifetime so long meetings do not turn silent.

- Wait for the exact active room-audio worker before delivering track
  authority.

- 2026-10-30: Distinguish topic, reliability, sender and size failures when
  rejecting room-audio track authority transport.

- 2026-10-30: Include the content-free refusal reason when a room-audio
  worker rejects signed track authority, without logging authority payloads.

- Fix room-audio dispatch receipts to return the stable semantic effect digest
  expected by Tenant Core, including its canonical trailing newline, allowing
  the coupled start and track transition to complete after LiveKit accepts the
  worker run.

- 2026-10-30: Renew expired room-audio source receipts locally before
  retrying their durable transfer to Tenant Core.

- 2026-10-30: Register the durable room-audio outbox delivery task during
  Celery autodiscovery so queued source transfers reach Tenant Core.

- 2026-10-30: Mark the bounded in-cluster room-audio callback as HTTPS at
  Django's trusted proxy boundary without following redirects.

- 2026-10-30: Allow the in-cluster `meet-api` service as the durable
  room-audio source callback host.

- 2026-10-30: Bind room-audio verification to the provider SID carried by
  the LiveKit job request before connecting to the RTC room.

- 2026-10-30: Await the LiveKit room SID property directly when binding
  room-audio worker execution to the observed provider room.

- 2026-10-30: Await the observed LiveKit room SID when binding room-audio
  worker execution instead of passing the SDK coroutine.

- 2026-10-30: Accept valid short LiveKit room SIDs in Room Audio start
  effects instead of applying the business-reference minimum length.

- 2026-10-30: Report the bounded processing stage when a Room Audio start
  effect is refused, without logging signed payloads or secret values.

- 2026-10-30: Bind room-audio start admission to the signed LiveKit room SID
  instead of comparing the provider room name with the Core business room ref.

- 2026-10-29: Retry semantically identical room-audio effects with refreshed
  signed envelopes without creating duplicate worker dispatches.

- 2026-10-28: Require msgpack 1.2.3 in the agents image to fix the
  high-severity CVE-2026-114613 deserialization memory leak.

- 2026-10-28: Persist content-free room RTC packet loss, concealment, jitter
  and round-trip evidence with mixer counters in the room-audio manifest v2.

- 2026-10-28: Fail room-audio runs when event-loop lag exceeds the fixed-clock
  continuity bound, for both post and live pipelines.

- 2026-10-28: Remove the silent bounded LiveKit audio queue from the room
  mixer path so every SDK-delivered frame reaches the explicitly counted
  application buffer.

- 2026-10-27: Compose one mixed Mistral live stream per authorized room, with
  unattributed transcript segments, bounded gaps and no per-participant ASR.

- 2026-10-27: Compose the post room-audio worker with exact LiveKit dispatch
  binding, private immutable storage and an inert-by-default Helm deployment.

- 2026-10-27: Publish completed room-audio sources through a durable signed
  Meet outbox, with room-bound worker authentication, exact replay and
  reclaimable Celery delivery leases.

- 2026-10-27: Complete post room-audio runs by validating the source bundle,
  verifying private object persistence and only then publishing it to Core.

- 2026-10-27: Persist completed room-audio artifacts under opaque immutable
  object keys, with idempotent replay and exact size/checksum readback.

- 2026-10-27: Build strict room-audio source manifests and ordered reconnect
  gap records from verified post-run completions.

- 2026-10-27: Record room-audio source reconnect gaps, source generations and
  final content-free mixer metrics in one completion receipt.

- 2026-10-27: Make signed post and live room-audio runs open only their
  declared output while retaining an explicit comparison mode.

- 2026-10-27: Bind room-audio tracks and Core authority to host-independent
  empty-room and maximum-duration lifecycle boundaries.

- 2026-10-27: Persist signed room-audio start authority before reconciling one
  exact LiveKit worker dispatch under a short reclaimable delivery lease.

- 2026-10-27: Refuse room-audio worker jobs unless their exact Core start
  authority is current, room-bound and mapped to one deterministic identity.

- 2026-10-27: Verify the Tenant Core room-audio start effect before accepting
  a room worker, including exact room, pipeline, source profile and bounded
  lifetime checks.

- 2026-10-27: Verify Tenant Core room-audio track authority inside the worker,
  rejecting lossy, participant-originated, expired, replayed or cross-room
  effects before any microphone can enter the consent-filtered room mix.

- 2026-10-27: Persist canonical room-audio track authority before delivering
  it to one exact worker identity, with signed binding checks and safe retry
  after a provider delivery failure.

- 2026-10-27: Add a fixed-clock room audio runtime with one bounded live-ASR
  provider, consent-filtered track readers and an independent post-audio sink.

- 2026-10-27: Treat LiveKit egress jobs that completed or reached their limit
  during a concurrent stop as successfully stopped instead of recording a
  false `failed_to_stop` terminal state.

- 2026-10-27: Expose privacy-safe room and TrackEgress topology metrics for
  comparing participant-track capture with the room-mixed audio pipeline.

- 2026-10-27: Add a fail-closed, consent-filtered room PCM mixer and a
  browser-free mono Ogg/Opus encoder for the staged room-audio migration.

- 2026-10-27: Add a French Mistral realtime transcription path with one
  bounded provider stream per microphone, secret-only configuration and an
  explicit OpenAI rollback. Preserve words split across append-only provider
  deltas and join punctuation correctly in the live transcript.

- 2026-10-27: Retry a native Track Egress start exactly once when LiveKit
  proves that the first job failed before producing media because its source
  connection timed out. Keep ambiguous delivery and unrelated duplicates
  fail-closed, and retain the failed provider job for audit.

- 2026-10-25: Update backend Brotli to 1.2.1 to fix the critical
  GHSA-9v8h-qqgm-4m35 decoder vulnerability in staging candidates.

- 2026-10-24: On the meeting page, My notes and its enrichment review fill
  the rest of the screen and scroll inside themselves instead of scrolling
  the whole page. Writing in them no longer draws a blue focus frame.

- 2026-10-24: Show note enrichment as a diff inside My notes: each suggested
  complement appears in green under the line it details, can be kept (✓),
  refused (✕) or corrected in place, then saved or cancelled from the bar
  under the note. Core inserts the kept complements under their lines
  (Platform profile meeting_notes_enrichment_fr_v2). Progress shows as a
  loader on the main button and problems as a single toast with one retry.
  A toolbar above the note holds « Enrichir mes notes » and undo / redo
  arrows (⌘Z / ⇧⌘Z) over the note history, typing and added complements
  alike; they replace « Annuler le dernier enrichissement ».

- 2026-10-24: Accept Core host invitation links and reject ambiguous
  invitation fragments while preserving existing host links.

- 2026-10-23: Give the server-rendered pages (page not found, sign-in
  expired or temporarily unavailable) the Mastrao look, in French: text and
  button on the left, illustration on the watercolor on the right. Replace
  the La Suite favicons with the Mastrao icon, which these pages and the
  recording download pages now declare, and remove the unused La Suite
  logos. The Outlook add-in icons and the email logo and brand name
  examples now use Mastrao too.

- 2026-10-23: Keep the LiveKit error handler stable when meeting preferences
  rerender the conference, so a voluntary departure does not request another
  connection while the feedback page is opening.

- 2026-10-23: Show the meeting assistant typing (three bouncing dots), then
  write out the answer that just arrived word by word. Answers already given
  appear at once, and reduced motion turns the animation off.

- 2026-10-23: Put the video icon before the summary and transcript icons in
  history, so they stay aligned on the right when a meeting was not
  recorded, and keep the participants aligned across rows.

- 2026-10-23: Match enrichment authority to the author displayed in history;
  reject guest notes even when the browser is signed in to an account.

- 2026-10-23: Let authenticated note authors request AI additions after
  a meeting, review and edit them, append explicitly, and undo the last
  addition while preserving the original text. Guest notes remain temporary.

- 2026-10-23: Show no video icon in history for a meeting that was never
  recorded; keep it, coloured by state, for a ready, processing, failed or
  expired video.

- 2026-10-23: Update the backend's Django REST framework to 3.18.3 to fix
  JSON charset handling, token revocation and Accept header vulnerabilities.
  Bound CI's FFmpeg/gettext installation and use Ubuntu's signed archive
  directly for those packages and Chromium's system dependencies to avoid
  the runner's slow Azure mirror.

- 2026-10-22: Gather the meeting assistant shortcuts in a "Shortcuts" menu of
  the composer, with 3D icons and a one-line hint for each shortcut.
  Show a request that did not go through as an assistant reply with a single
  "Try again", which rereads the conversation and replays the same request
  only if it never landed.
  Open the conversation on its last message and follow new ones.

- 2026-10-22: Lay the meeting detail header out from the width the page
  actually gets: on tablets, or beside the docked assistant, the title keeps
  its line and the video and assistant buttons move under it.

- 2026-10-22: Show a meeting's dossier as a pill under its date in history.
  Its menu opens the dossier in a new tab or changes it; an unfiled meeting
  shows a grey "Classer dans un dossier" pill. Drop "dans Platform".

- 2026-10-22: Keep expired or replayed OIDC callbacks rejected while offering
  a clean login restart. Identify the active account when a meeting is
  inaccessible and allow switching accounts.

- 2026-10-22: Link organization administrators to Platform usage and budget
  settings, and distinguish an internal transcription suspension from missing
  audio while preserving available results. Alert thresholds never pause ASR.

- 2026-10-22: Make the meeting assistant readable: a step-by-step loader until
  the transcript is ready, answers without systematic warnings, time-only
  source chips, the follow-up e-mail as a card to copy or open in the mail
  app, and "Clear the conversation" in a menu.
  Keep the video retention date under its button from overlapping the meeting
  time when the assistant is docked.

- 2026-10-21: Preserve the failed native ASR delivery stage and bounded public
  Core diagnostics in private-safe worker logs without changing retry state.

- 2026-10-21: Update backend and agents certifi to 2026.10.19 and Pillow to
  13.0.0 to clear fixable HIGH/CRITICAL findings in staging candidate scans.

- 2026-10-21: Distinguish notes load and access failures from unsaved drafts
  in meeting history and the in-call editor, preserving recovery feedback.

- 2026-10-21: Expose the staging Signal source run/attempt in GitHub metadata
  and emit a sanitized dispatch acceptance diagnostic without claiming
  deployment.

- 2026-10-21: Prepare a disabled publication Signal to the existing staging
  selection workflow after a successful develop CI run. Keep first selection
  review and live activation separate.

- 2026-10-20: Restyle the scheduled-meeting invitation e-mail in the Mastrao
  identity and in French: Mastrao logo, meeting card with date and time, join
  button with a copyable link, and the same video-recording consent notice,
  in French. The subject names the meeting and its start, on one line.

- 2026-10-20: Wait for both expected staging participants after joining or
  rejoining before measuring media; keep strict roster checks during sampling.
  Diagnose unclosed peers at departure using lifecycle flags and live-track
  counts, while preserving the requirement that every peer closes.

- 2026-10-20: Distinguish private notes local and Core HTTP refusals
  using closed diagnostics without note, credential or identity data.

- 2026-10-20: Locate staging media qualification failures with private-safe
  participant, connection-state and stream counts.

- 2026-10-20: Diagnose staging Meet departure checks without private data.

- 2026-10-20: Configure the private Core read and write endpoints for
  personal meeting notes in the staging overlay.

- 2026-10-20: Prepare a two-party staging browser test with synthetic media,
  authenticated fixtures, reload/rejoin and leave checks. Keep live execution
  and automatic delivery separate from local probe validation.

- 2026-10-20: Update backend and agents aiohttp to 3.14.4 for
  CVE-2026-111064 and GHSA-2g87-pp6c-29x5.

- 2026-10-20: Diagnose Platform bridge refusals without private request data.

- 2026-10-19: Keep listed folders in place while more load in the meeting
  filing palette, with a loading label on the load-more row. Tidy the
  palette footer and assistant close action.

- 2026-10-19: Redesign the past meeting page: pill tabs with 3D icons, the
  summary as a meeting sheet, coloured transcript speakers, copy actions and
  centred tab states. Dock the meeting assistant on the right on wide screens
  and open it as a drawer elsewhere. File meetings through a keyboard palette.
  Label the video download, hide it when nothing was recorded, and move the
  workspace sidebar to the Platform Bleu nuit look with 3D icons.

- 2026-10-18: Show the canonical summary review and publication state in Meet,
  including publications with no accepted items. Keep missing review state
  neutral.

- 2026-10-18: Refresh Meet runtime security patches and Python dependencies
  rejected by the staging image scan. Keep the HIGH/CRITICAL gate unchanged.

- 2026-10-18: Prepare immutable Meet images and bounded Argo migrations.
  Scan each candidate archive before publishing the same image bytes.
  Keep staging adoption and automatic delivery awaiting operator bindings.

- 2026-10-17: Add an optional direct database route for subtitle convergence
  session locks, preserving the default route and proving session ownership.
  Mask the credential-bearing route in Django exception reports.

- 2026-10-17: Prepare native ASR queue alert rules with operator-supplied
  thresholds and document the missing VISIO Pod/DB alert evidence.

- 2026-10-17: Document the passive staging database receipt for Gate 1, with
  read-only capacity, session and refusal evidence; no pooler or deployment.

- 2026-10-16: Pull CI PostgreSQL 16 and Redis 5 from the public image cache
  to avoid ECR download quotas blocking backend tests before startup.

- 2026-10-16: Accept scoped Commitizen and existing Gitmoji commit titles
  in CI while keeping the required message body and title checks.

- 2026-10-16: Allow a new explicit assistant question or proposal after a
  terminal unknown request, without replaying that request. Keep processing
  turns and unconfirmed local commands blocking until their state is resolved.

- 2026-10-16: Open the currently authorized folder from the meeting result
  and summary using Platform's canonical path and configured origin. Restore
  navigation after reload for readers without filing rights, and withdraw
  stale links while rereading permissions or after access is lost.

- 2026-10-16: Connect the meeting result to its private assistant thread,
  sourced answers and three editable, copyable proposals. Show source coverage,
  abstention and technical failures separately; reread current rights and
  exact cited versions. Recover uncertain commands without duplicate requests
  and confirm deletion of the private thread without changing personal notes.

- 2026-10-16: Bridge authenticated classification, folder search/creation and
  private assistant commands through bounded, CSRF-protected Django endpoints.
  Core remains authoritative for storage, permissions and source access.

- 2026-10-16: Connect Meet detail and summary filing to authorized folder
  search and creation, with explicit sharing information, durable receipts,
  conflict refresh and attachment retries that reuse an already created folder.
  Restore the folder label from authorized canonical reads after reloading.

- 2026-10-16: Keep meeting result navigation and independent call, summary and
  transcript states visible, including unconfirmed endings and newer source
  versions awaiting verification. Keep explicitly empty summary sections
  visible and preserve the existing private notes editor.

- 2026-10-16: Restyle personal notes as a blank page with a discreet privacy
  and save status line, an inline problem banner and a muted placeholder, and
  show the whole note at the bottom of the meeting page with its 3D icon.

- 2026-10-16: Add author-only personal meeting notes alongside Messages and
  Transcript, with durable Core storage, autosave, conflict recovery and
  personal access after a meeting ends.

- 2026-10-16: Expose aggregate native ASR pipeline metrics with a bounded
  seven-day history window and no customer identifiers.

- 2026-10-16: Record the PgBouncer transaction-pooling contract and guard
  Django's safe connection defaults.

- 2026-10-13: Stop native ASR redispatch when Core reports exhausted provider
  retries as a terminal failed outcome.

- 2026-10-13: Dispatch each bounded native audio source with an exclusive
  reservation so multiple meeting tracks can transfer concurrently.

- 2026-10-12: Show a dedicated "link no longer available" screen with a
  broken-link illustration and a way back home when a guest link has expired
  or been disabled, instead of the join page with an error sentence.

- 2026-10-12: Let a signed-in browser redeem a valid guest invitation without
  replacing or shortening its account session, while preserving exact-room
  host priority and guest-scoped media identity.

- 2026-10-12: Authorize the isolated native ASR ready and retry workers to
  reach only PostgreSQL, Redis, object storage, the bounded Core relay and the
  native ASR Gateway in staging.

- 2026-10-12: Keep native ASR delivery recoverable after repeated local claims
  until Core records a result, authorizes a retry, or returns a terminal
  outcome.

- 2026-10-12: Refill native ASR worker capacity immediately after a durable
  completion so pending sources do not wait for the reconciliation CronJob.

- 2026-10-11: Add bounded KEDA PostgreSQL scaling contracts for the separate
  ready and retry native ASR worker lanes using aggregate depth and oldest due
  age, with active lease counts exposed for observation. Scaling is disabled
  until the cluster operator and read-only database authentication are
  installed.

- 2026-10-11: Route fresh and retrying native ASR work through separate
  bounded worker lanes so neither new meetings nor due recovery work can
  starve under sustained load.

- 2026-10-11: Dispatch each retained native audio source to ASR immediately
  after its durable receipt, while keeping bounded reconciliation for recovery.

- 2026-10-11: Show the running recording badge at the left end of the call
  controls on wide screens, keeping the record button among the controls.

- 2026-10-11: Show meeting videos like summaries and transcripts in the
  history (3D camera, Télécharger button beside the title), style the
  download pages on the Mastrao watercolor card, show recording agreement
  requests and states in a floating card above the call controls, and show
  the video states in the local preview.

- 2026-10-11: Configure the video recording template independently from the
  public Meet URL so isolated Egress workers can load it locally.

- 2026-10-11: Keep participants visible in video recordings with their names
  and initials when cameras are off, while preserving active speakers, room
  audio and screen sharing.

- 2026-10-11: Show retained video status in meeting history and let authorized
  users open it through a short-lived Platform access grant.

- 2026-10-10: Keep one anonymous guest identity per browser session and show
  pending participant agreements after a recording start request is checked.

- 2026-10-10: Keep the recording startup status visible until the
  authoritative provider transition reaches the room.

- 2026-10-10: Settle subtitles after an applied canonical room close without
  contacting LiveKit or scheduling reconciliation and snapshot retries.

- 2026-10-10: Stop subtitle reconciliation when a canonical room closes,
  including pending close retries without a LiveKit room-finished webhook.

- 2026-10-10: Show a recoverable sign-in page when OIDC UserInfo is rate
  limited, including after redirects, preserving one-time state, nonce and
  PKCE validation. Keep JWKS throttling unchanged for signed UserInfo.

- 2026-10-10: Reconcile timed-out video recording starts without losing a
  confirmed provider egress or overwriting a concurrent terminal state.

- 2026-10-10: Show sparse darker watercolor patches in the public home
  ribbon, with a seamless mirrored texture.

- 2026-10-10: Wind a watercolor ribbon behind the three public home
  arguments on wide screens, as on the Mastrao landing page.

- 2026-10-10: Authorize staging Meet and metadata collector traffic on the
  bounded Core relay pod port while preserving the public Core service port.

- 2026-10-09: Preserve native ASR retry deadlines and delivery recovery so a
  provider rate limit can resume without exhausting Meet's local retry budget.

- 2026-10-09: Publish the three staging candidate images after develop CI
  passes on push or CI dispatch at the exact run SHA; retire standalone
  publication, separate retry tags and receipts by run and attempt, and
  reserve production automation for later.

- 2026-10-09: Split the public home closing section into two watercolor
  cards: sign in to create a meeting, or join one directly with its code
  or link, and show the 3D meeting icon beside "Mastrao Visio" in the hero.

- 2026-10-09: Remove unused qualification commands and the redundant Helm
  prefix self-test while keeping rendered recording route checks.

- 2026-10-09: Show recording startup while the host request is in flight.

- 2026-10-09: Rejoin a departed host directly inside Meet with renewed host
  authority, and keep the authenticated home usable with incomplete profiles.

- 2026-10-08: Check actual Helm worker queues and align the manual Core HTTP
  qualification with scoped shared-schema recording effects.

- 2026-10-08: Keep native policy test fixtures stable across clock changes,
  run the existing Mastrao Helm checks and build cached mails with npm.

- 2026-10-08: Forward governed TrackEgress audio to native ASR with its OGG
  filename, codec and media type.

- 2026-10-08: Accept LiveKit-redacted S3 credentials while matching every
  non-secret TrackEgress output field exactly.

- 2026-10-08: Make the PPTX extension fallback test independent of the
  operating system MIME registry while keeping its exact type assertion.

- 2026-10-08: Remove duplicate mail caching, simplify workflow contract
  assertions and retire personal Mac-only interoperability harnesses.

- 2026-10-08: Remove S3 smoke source assertions covered by behavior tests.

- 2026-10-08: Align the signed native capture profile with the existing
  TrackEgress OGG/Opus request and source manifest.

- 2026-10-08: Hide the obsolete LiveKit recording banner in canonical Mastrao
  rooms so stopping video cannot leave a false recording status.

- 2026-10-08: Remove the retired consent preview from the existing gallery
  route test expectations.

- 2026-10-08: Run existing frontend unit tests in the lint gate and build
  the SDK after lint and formatting with one dependency install.

- 2026-10-08: Pull only the pinned AMD64 S3 emulator used by backend tests
  and remove the test that required unused ARM64 pulls and image removals.

- 2026-10-08: Enforce the existing PPTX MIME assertion as a passing test.

- 2026-10-08: Check added print calls, including top-level calls, without
  rejecting removed lines, unchanged context or fingerprint calls.

- 2026-10-07: Retire inherited Docker Hub and Argo CD publication, Crowdin
  download PRs and Helm chart publication workflows.

- 2026-10-07: Align the candidate publication runbook with the current
  `develop` default branch and publication restricted to that branch.

- 2026-10-07: Exclude the LiveKit transcription agent from the human video
  roster while keeping malformed participant records fail-closed.

- 2026-10-07: Authorize native transcription from the meeting policy once per
  grant, session and policy when issuing media, without a participant audio
  consent screen or provider copy. Rename the coordinated Core endpoint to
  `MASTRAO_CORE_NATIVE_AUTHORIZATION_ENDPOINT`.

- 2026-10-07: Treat the host recording action as the host video decision and
  ask present guests only after that action.

- 2026-10-06: Declare the two private video invitation endpoints in the staging
  overlay and document the coordinated relay delivery and rollback.

- 2026-10-06: Reject invitations without complete planned meeting times
  before creating the meeting or claiming an email send.

- 2026-10-05: Invite optional email recipients to planned meetings with
  personal video choices and an honest email send status.

- 2026-10-06: Keep video choices available while recording start is queued,
  until Core locks the choices, with host Stop and no second Start.

- 2026-10-05: Start video with the host recording button and keep video
  choices separate from the native microphone transcription notice.

- 2026-10-06: Display the sealed normal Mistral standard-retention profile
  before initial or delayed participant transcription consent.

- 2026-10-06: Name immutable audio and profile checks in normal ASR attempt
  replay and remove unused test bindings.

- 2026-10-06: Consume normal post-meeting transcription submit v4 and egress v2
  without campaign bindings, retain approved budgets and authority limits, and
  reconcile only normal intents with recovery-only fencing after uncertain
  sends.
  Persist the dedicated transcription notice for exact replay and egress grant
  validation independently of the recording notice.

- 2026-10-05: "Rejoindre" on a planned meeting now opens the room directly,
  without the intermediate "Reprendre cette réunion" page.

- 2026-10-05: Show the time left on today's planned meetings and make their
  "Rejoindre" button stand out in the quarter hour before the start.

- 2026-10-05: When planning a meeting for today, offer only coming times and
  reject a start time that has already passed.

- 2026-10-05: Sort the home day into "À venir" and "Terminées", with a red
  "now" line between them on today.

- 2026-10-05: Turn the room info panel into "Partager la réunion": a short
  explanation, the invitation link with a copy button, and who gets in.

- 2026-10-05: Give application menus (profile, Nouveau, participants,
  options) their intended compact 8px corners instead of 16px.

- 2026-10-05: Keep the selected day readable when it is today in the date
  picker, and show the local preview calendar in the app language.

- 2026-10-05: Redesign "Planifier une réunion" with a tinted header, a
  calendar with quick picks and quarter-hour time slots showing durations.

- 2026-10-05: Show loading buttons with a thin ring in place of the icon,
  keeping the button at full colour instead of greying it out.

- 2026-10-05: The meeting detail "Retour" link now returns to the list the
  meeting was opened from: the home day or the history.

- 2026-10-05: Show an interrupted transcription as a small floating
  "Reconnexion…" bubble that leaves the transcript untouched.

- 2026-10-05: When a guest opens an incomplete invitation link, let them
  paste the complete link from the e-mail and join from the same page.

- 2026-10-05: Plan meetings with an optional title, browser-local date and
  times persisted canonically, and keep immediate guest and host access.

- 2026-10-05: Show planned meetings on their scheduled home day after
  creation and reload, with canonical times and existing host access.

- 2026-10-05: Move settings to a row above the sidebar profile, kept as a
  white button with a menu chevron.

- 2026-10-05: Simplify the meeting conversation panel: one fixed title, small
  tab pills with an unread dot, and plain transcription notices.

- 2026-10-05: Show recording as a solid red pill with a pulsing dot and a
  short "Arrêter" action for the host.

- 2026-10-05: Load the meeting detail with a skeleton of its own shape:
  title, date line, and the Summary and Transcript cards.

- 2026-10-05: Cache WebP and AVIF illustrations for 30 days like the other
  static assets, instead of downloading them again on every view.

- 2026-10-05: Share durable guest lobby links and recover host access to
  the same meeting through an authenticated, repeatable handoff.

- 2026-10-05: Keep the selected home day when coming back from a meeting,
  show the retry of a failed history page, and fix sidebar focus order.

- 2026-10-05: Label the host recording stop action in the meeting control
  bar, preserving the meeting and the existing permanent recording stop.

- 2026-10-04: Open the meeting panel on arrival with the live transcript
  selected first and Messages second, preserving keyboard focus on the tabs
  and returning to the opening control on close, keeping small screens usable.

- 2026-10-04: Show the guest invitation for meetings created for later,
  disable copying unavailable links, and remove the permanent meeting promise.

- 2026-10-04: Move recording status into a compact meeting control bar
  indicator on desktop and mobile, hiding the duplicate visual banner.

- 2026-10-04: Give meeting status badges a shape per status, put participants
  and statuses on a second line on small screens, and restore focus on home.

- 2026-10-04: Remove the "Mastrao Visio" block from the sidebar; settings
  open from a gear next to the now white profile card.

- 2026-10-04: Show the meeting history as one card with the day in a left
  column and a thin vertical line, the day above its meetings on mobile.

- 2026-10-04: Show the past meetings of the selected day in the home
  calendar as event blocks with alternating accent colours.

- 2026-10-04: Group the meeting history by day ("Aujourd’hui", "Hier", then
  the date) instead of by month, rows keep only the time and duration.

- 2026-10-04: Tint the history section header grey while not ready or empty
  and pink when processing failed, with a dot and visible explanation.

- 2026-10-04: Show a thin animated progress bar under the Summary and
  Transcript headers while their content is prepared, without clock icon.

- 2026-10-04: Show the meeting history participants as overlapping initial
  bubbles read from `participant_names`, up to three, or two and "+N".

- 2026-10-04: Replace the summary and transcript status pills of the meeting
  history list with the 3D icons and a shaped status badge, the exact status
  shown on hover and read with the meeting link.

- 2026-10-04: Show the generated 3D illustrations for Summary and Transcript
  in a tinted header of each meeting history section.

- 2026-10-03: Persist a recording refusal as one authoritative decision so
  transcription consent cannot leave the lobby in a partially saved state.

- 2026-10-03: Remove the funny-effects rollout gate while retaining Konami
  access and explicit effect selection before video processing.

- 2026-10-03: Make desktop noise reduction available without a rollout flag,
  preserving mobile exclusion and the explicit user preference.

- 2026-10-03: Remove transcription and recording rollout gates while retaining
  participant roles and server recording capabilities.

- 2026-10-03: Centralize canonical meeting lifecycle observation, preserving
  close retries, masked access errors and paced lobby admission.

- 2026-10-03: Remove unused participant helpers, browser detection and a
  retired icon export without changing meeting behavior.

- 2026-10-03: Document the audited Meet simplification plan and its bounded
  first wave, with independent review and validation before integration.

- 2026-10-03: Let hosts choose between leaving alone and ending the meeting for
  everyone, then route departed hosts through Platform before they rejoin.

- 2026-10-03: Stop drawing a focus frame around page headings that receive
  programmatic focus on arrival; screen readers still announce them, and
  interactive controls keep their keyboard focus ring.

- 2026-10-02: Record each participant microphone directly as one private Ogg
  Opus object and send its signed reference to the transcription pipeline.

- 2026-10-02: Preserve live transcript speaker names across panel toggles and
  participant reconnections, including for non-host participants.

- 2026-10-02: Keep each live transcript speaker's display name and color after
  that participant leaves the meeting.

- 2026-10-02: Make post-meeting transcription part of the normal governed
  recording lifecycle and retire its duplicate runtime feature flag. Keep ASR,
  Celery, recording authority, artifact and security configuration fail-closed.

- 2026-10-02: Prefer the participant with the largest strict VAD overlap for
  post-meeting transcript segments while keeping true overlap ties anonymous.

- 2026-10-02: Attribute post-meeting transcript segments from unique VAD
  evidence before falling back to the diarizer's reusable acoustic cluster.

- 2026-10-01: Persist separate staging network policies for the subtitle agent
  and metadata collector, preserve the collector's Core and S3 access, and
  limit OpenAI egress to live transcription.

- 2026-10-01: Group consecutive live transcript segments from the same
  participant and microphone into one readable speaker turn.

- 2026-10-01: Map multiple acoustic voice clusters back to the same real
  participant when the speaker timeline provides unambiguous evidence.
- 2026-10-01: Remove the in-video captions control from the meeting bar and
  present live transcript entries as compact speaker bubbles inside meeting
  tools.

- 2026-10-01: Send the signed managed-profile diarization setting to the ASR
  gateway so post-meeting transcripts keep separate acoustic speakers for
  participant-name mapping.

- 2026-10-01: Retry post-meeting transcription when local temporary storage
  cannot create or copy the verified recording source.

- 2026-10-01: Keep the live transcript inside the extensible meeting tools
  panel, preserve the separate in-video captions control, and clarify its
  accessible label.

- 2026-10-01: Preserve authenticated participant names in post-meeting
  transcripts by rebuilding missing terminal speaker evidence from durable
  host and admitted guest grants.

- 2026-10-01: Prevent live transcript panel remounts from restarting subtitles
  after the room has already started successfully in the current LiveKit
  session, while a new session of the same room starts again.

- 2026-10-01: Keep subtitle startup stable across refreshed room JWTs while
  retaining the latest token for explicit retries.

- 2026-10-01: Show participant display names in the live transcript panel,
  label departed speakers as unknown instead of exposing their technical
  identity, and stop repeating the subtitle start request on room polling.

- 2026-09-30: Start the live subtitle intent when opening the live transcript,
  deduplicate concurrent CC/panel requests, and gate controls on runtime
  subtitle capability.

- 2026-09-30: Accept the managed Mistral demo transcription profile while
  preserving the separate native test profile contract.

- 2026-09-30: Preserve a finalized recording artifact when room closure races
  with the final internal recording-status save.

- 2026-09-30: Preserve transcription authority while a locally verified
  recording artifact is still processing its Core finalization callback.

- 2026-09-29: Add closed staging candidate publication for the agents image,
  record its build context in the immutable receipt, and allow the subtitle
  agent Helm image to be pinned by digest with secret-referenced OpenAI
  credentials. The chart rejects malformed digests and literal OpenAI keys.

- 2026-09-29: Harden live subtitle shutdown before canary by treating a
  finished room as stopped when LiveKit reports it missing, closing database
  state before remote kill-switch calls, and bounding contention retries.

- 2026-09-29: Add an opt-in LiveKit Agents worker path using exactly
  `gpt-live-transcribe`, with one stream per audio track, versioned interim and
  final envelopes, gap markers, reconnect handling, and clean shutdown. Keep
  the existing provider path and the backend activation flag unchanged.

- 2026-09-29: Add a feature-gated live transcription side panel.

- 2026-09-29: Expose the derived Meeting base contract to Django settings so a
  complete configuration really enables it, and drop the lone close endpoint
  from the env templates so installations without Mastrao still start.

- 2026-09-29: Derive the governed Meeting base contract atomically from its
  complete signed configuration and retire the room-adapter, host-handoff and
  media-binding feature flags without affecting unconfigured fork installs.

- 2026-09-29: Consume backend-only versioned live transcription state
  packets, validate reliable server attribution, order state transitions by
  room version, resync on gaps, and preserve the last reliable state when
  REST fails. Keep lk.transcription focused on segments; no provider or
  staging changes.

- 2026-09-29: Make canonical host close part of the normal Meeting contract,
  keep explicit provider-room creation mandatory for governed rooms and retire
  the duplicate Meet close feature flag.

- 2026-09-29: Make exact subtitle-agent convergence the normal behavior and
  retire the ROOM_SUBTITLE_CONVERGENCE_ENABLED flag, and run subtitle
  reconciliation and status-packet retries on the generic backend queue so
  stops and cleanup never wait behind serial ASR jobs.

- 2026-09-29: Remove the subtitle start deadlock class by enforcing Room to
  Control row-lock order, separating durable intent from provider convergence,
  and adding a permanent exact room-key registry plus bounded PostgreSQL
  session advisory locks. The robust deduplication path is feature-flagged
  off by default, OFF cleanup remains serialized, and synchronous callers have
  a bounded budget. Added real-PostgreSQL lock, deduplication, stop-during-
  start, and contention coverage; no staging or audio/video pipeline change.

- 2026-09-29: Accept a Core-signed transcription submit while a locally
  verified recording artifact is waiting for its Core finalization response.

- 2026-09-29: Accept the Platform staging demo transcription profile (Mistral
  EU, standard retention, test data only) and refuse it if it claims ZDR.

- 2026-09-29: Isolate latency-sensitive native audio admission on its own
  Celery worker so unrelated backend jobs cannot delay post-meeting capture.

- 2026-09-29: Make the signed guest invitation boundary part of the canonical
  Meeting contract and retire the duplicate Meet guest-invitation feature flag.

- 2026-09-29: Make subtitle starts retry CAS conflicts idempotently for the
  same provider, reserve 409 for an active provider switch, and keep the
  default control provider as legacy until the provider-specific integration
  lands. Add concurrent-start and provider-scoped kill-switch coverage.

- 2026-09-29: Harden Backend B subtitle convergence: repeated starts are
  idempotent, provider changes return 409, dispatch generations and exact
  agent identity fence cleanup, OFF transitions use list-delete-list, late
  creates remain stoppable, DataPackets use the versioned reliable topic with
  bounded retry, and the provider-scoped kill switch is available. Added
  PostgreSQL concurrency and publication regression coverage. No staging,
  frontend, audio/video pipeline, or real transcription provider claim.

- 2026-09-29: Add the isolated Backend B subtitle-agent reconciler: durable
  participant readiness and identity, desired/observed/pending projection,
  reliable post-commit LiveKit status packets, list-delete-list cleanup,
  bounded Celery retries, room-finished shutdown, CAS fencing, kill-switch
  handling, and provider-active conflict protection. Backend-only; no
  staging, frontend, audio/video pipeline, or OpenAI provider changes.

- 2026-09-29: Stabilize subtitle generations, current-room selection,
  PostgreSQL constraints, and concurrent CAS writes.

- 2026-09-29: Add room-scoped subtitle control state, monotone CAS versions,
  closed reason codes, permissions, and a private snapshot endpoint.

- 2026-09-29: Preserve the last readable meeting-history content while a newer
  artifact is temporarily unavailable, poll recent processing states with
  bounded backoff and jitter, and announce localized partial-content states
  accessibly.

- 2026-09-29: Preserve monotonic transcript and summary history states across
  polling, distinguish processing, empty, unavailable and partial results, and
  bind summaries to the exact transcript digest and revision they summarize.

- 2026-09-28: Route latency-sensitive native audio admission through a
  dedicated short-task queue consumed outside the serial ASR worker.

- 2026-09-28: Keep live transcription in one room-scoped store fed by the
  lk.transcription text streams and the legacy transcription events, with
  immutable finals, per-track segment identity, bounded history and gap
  markers, shared by the compact subtitles.

- 2026-09-28: Ignore native transcript capture egress events in the legacy
  recording webhook path, so native completion does not trigger a 500 error.

- 2026-09-28: End the shared Platform session when a user signs out from Meet,
  then return to Meet through the state-protected OIDC logout callback.

- 2026-09-28: Keep an invited guest out of the terminal meeting screen when a
  masked or transient lifecycle lookup returns 404, and resume lobby entry as
  soon as the authoritative lifecycle confirms that the meeting is open.

- 2026-09-28: Redesign the meeting-not-found page with an illustration,
  translated copy in every language, a readable example link, and actions to
  go back home or enter another meeting code.

- 2026-09-28: Pick the interface language from the shared mastrao_lang
  cookie, then the first supported browser language (fr, en, nl, de), and
  fall back to English instead of French. Only an explicit choice writes the
  cookie, on the parent domain, so Mastrao applications share it.
  The legacy i18nextLng guess is ignored, so users pick a language once more.

- 2026-09-28: Wait up to 20 seconds for Platform to create a canonical
  meeting, longer than its bounded wait for the new meeting projection.

- 2026-09-28: Share canonical rooms through a host-bound guest invitation URL
  instead of the raw room URL, while preserving ordinary room sharing and
  failing closed when the secure link is unavailable.

- 2026-09-27: Fix review findings on the Mastrao UI alignment: permission
  badge no longer covers the mic toggle, round reaction buttons, wrapping
  mobile menu captions, accessible destructive and primary hover contrast,
  keyboard focus kept clear of the sticky home header, and every icon
  imported from @/icons.

- 2026-09-27: Allow an OIDC organizer holding the canonical host grant to
  receive their LiveKit media identity and enter the meeting they created.

- 2026-09-27: Restore the optional "learn more" link on the public home when
  a deployment sets FRONTEND_MANIFEST_LINK, lost with the new public home.

- 2026-09-27: Align the Meet frontend with the Mastrao Platform look: shared
  dialogs, platform buttons and Heroicons, softer text inks, compact room
  menus and side panels, orange permission state in the call bar, a new public
  home, and illustrated loading, error and empty states. No change to the
  LiveKit audio and video runtime.

- 2026-09-27: Prevent the authenticated Meet workspace from crashing when an
  OIDC profile has no full name, falling back to the user email.

- 2026-09-27: Add the authenticated, same-origin Platform bridge for canonical
  Meet room creation, creator-scoped history, transcripts and summaries while
  keeping the OIDC access token in the server-side session.

- 2026-09-27: Add the authenticated Mastrao Meet home, canonical idempotent
  meeting creation, and creator-scoped history with transcript and summary
  states, without changing the LiveKit conference runtime.

- 2026-09-26: Stop canonical lifecycle polling when a missing or closed room
  has no lifecycle projection, while retaining retries for transient failures.

- 2026-09-26: Track the staging Meet API network policy and allow only the
  Platform OIDC host over HTTPS.

- 2026-09-25: Keep the call Room stable across device changes and allow
  participants to leave after terminal disconnection, keeping the room id
  that restores their platform return link.
- 2026-09-25: Persist explicit microphone/camera choices, safely release
  push-to-talk, and stop late camera previews after settings close.

- 2026-09-24: Replace inaccessible MinIO images in backend CI with the official
  Moto S3 emulator pinned to its multi-architecture index, and smoke a real S3
  create/put/get/delete cycle through boto3 before backend tests.

- 2026-09-23: Add separate, digest-receipted staging candidate publication
  for the Meet frontend and backend images without applying either candidate.

- 2026-09-22: Restrict Meet ID tokens to the configured OIDC issuer, client,
  authorized party, signing algorithm, non-empty subject and required lifetime
  claims, and refuse malformed tokens before any provider key lookup, while
  retaining the existing nonce, callback state, PKCE and signed UserInfo flows.

- 2026-09-22: Scan lobby keys within the staging Redis ACL when listing
  participants and clearing rooms. Preserve room isolation and filtering,
  with regression coverage for restricted caches.

- 2026-09-21: Stabilize Platform return expiry assertions

- 2026-09-20: Preserve native capture admission for already-correlated RTC
  connections after their join grant expires; retain the exact bound session
  and grant authority checks and add a focused regression test.

- 2026-09-20: Publish meeting camera video as H.264, matching the recording
  contract and avoiding VP9 transcoding overhead in RoomComposite Egress.

- 2026-09-20: Consume the canonical in-memory prejoin media choices when
  connecting to LiveKit, so a camera enabled immediately before joining is
  published without racing a second persisted-choice hook.

- 2026-09-20: Wait for the host to publish a real LiveKit media track before
  requesting RoomComposite recording activation.

- 2026-09-19: Pin LiveKit Egress 1.13.0 for RoomComposite after 1.14.1's
  Vite 8 default template aborted before `START_RECORDING`; remove its retired
  SDK-source switch and guard the accepted image in CI.

- 2026-09-17: Compose the accepted PR #19 Visio interface with the R5 native
  capture, transcription and source-transfer runtime on one local integration
  branch; no staging deployment or provider call is implied.

- 2026-09-12: Preserve Gateway-sanitized forwarding headers through the
  frontend nginx proxy and close all exact public media-auth paths before the
  API/SPA fallbacks; no Gateway or staging deployment is implied.

- 2026-09-11: Seed the CSRF cookie when serving the native audio decision form,
  including anonymous guest sessions; retain protected decision POSTs and test
  the fresh-browser GET-to-POST path with missing and incorrect token
  rejection.

- 2026-09-11: Serve the public LiveKit signaling URL from the frontend
  configuration endpoint consumed by Conference; preserve private server API
  routing and the legacy fallback. Add a red/green endpoint regression test.

- 2026-09-11: Record real Resend-confirmed Platform login and creation of the
  Visio qualification organization; retire the email activation blocker without
  claiming native two-voice completion.

- 2026-09-11: Record the prepared Platform test-confirmation channel and its
  operator activation gate; native two-voice qualification remains unproven.

- 2026-09-11: Record the real Platform account bootstrap result for native
  qualification: password signin is blocked by EMAIL_NOT_VERIFIED, with no auth
  bypass or provider activation.

- 2026-09-11: Project video activation availability separately from the Core
  policy and honor it in the conference, so native-audio-only sessions do not
  automatically request disabled video recording. Keep backend refusal and
  legacy frontend compatibility.

- 2026-09-11: Allow canonical native preentry to read/synchronize Core
  recording policy with video disabled; expose a native-only reconciliation
  command independent of video finalization. No change to consent authority or
  video/ASR activation gates.

- 2026-09-10: Separate browser LiveKit signaling URL from the private server
  API endpoint, preserving the existing default when no public URL is
  configured.

- 2026-09-10: Freeze each native epoch's server-session display label before
  admission delivery, retain it across retries and carry it as signed
  display-only metadata to Core. Keep missing names explicit and leave capture
  authority/provider grants unchanged; no product activation.

- 2026-09-10: Add a dark native ASR delivery worker and scoped Core/gateway
  client. Persist Core's verified result receipt before acknowledging gateway
  cleanup; retain source/epoch identity, finite retries and lease fencing
  without recording/video dependencies or direct provider/storage access.

- 2026-09-10: Add dark ended-epoch native audio materialization and claimed
  transfer to Core, bounded to the existing 16 MiB private-object limit.
  Preserve exact fragment manifests, independent source identities and retry
  receipts; no direct storage/provider access, no video-finalization
  dependency, no native ASR or full-meeting coverage claim.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- 2026-09-10: Connect the Meet lobby to Core's native preentry notice with
  explicit accept/refuse, exact text/retention, session-bound CSRF-protected
  decisions and no media token before confirmation. Preserve the independently
  consented legacy recording scope and journal host issuance on both entry
  routes. Deliver fresh native microphone observations from durable RTC epochs
  via the existing worker/reconciler, with claim fencing, bounded retry and no
  queued bearer (migration 0044). Local browser/HTTP/PostgreSQL proofs only;
  native flags remain disabled and no real-media completeness or capacity is
  claimed.

- Qualify exact native participant-token digests through TypeScript Core
  verification/signing and Python Meet issuance, RTC intake and HTTP Start;
  synthetic consent/provider only, no activation.

### Fixed

- 🐛(backend) put a timeout on every LiveKit API call
- 🐛(frontend) render the dedicated error and loading states in the local
  preview gallery
- 🐛(backend) disable server-side cursors for transaction pooling #180

- 🐛(docker) pin public MinIO server and client registry references

- 🐛(frontend) preserve share glyphs and compact host toolbar visibility

- 🎨(frontend) use native solid icons throughout the interface
- 🎨(frontend) align meeting controls and clarify form and status colors
- 🎨(frontend) preview accessibility within the meeting settings dialog

- 🐛(frontend) preserve desktop meeting controls in narrow windows
- 🐛(frontend) restore notification and screen-share warning contrast

- 2026-09-10: Accept a distinct Core-signed native stop command only for an
  existing exact capture intent; commit a sticky stop latch and return signed
  requested/drained snapshots without starting media. Add local PostgreSQL,
  refusal/rollback and TypeScript/Django contract interop tests. No provider,
  ASR or application activation.

- 2026-09-10: Connect native capture stop/drain to the existing bounded
  recording reconciler (migration 0043). Persist
  closure/epoch/quarantine/retention stop latches before exact-job StopEgress,
  retain unknown outcomes, and require a separate terminal observation. Add 27
  local PostgreSQL/HTTP/command regressions, including concurrent workers, lost
  replies and failed terminal commits. Canonical Core stop effects/receipts,
  real media durability and production scheduling remain unqualified; admission
  stays disabled.

- 2026-09-10: Add a disabled-by-default Core-signed native microphone start
  consumer with migration 0042, a committed send-once intent per RTC epoch,
  exact Egress reconciliation and signed execution receipts. Reject crossed
  grants, non-microphone tracks and duplicate admission; resolution survives
  admission rollback. Local PostgreSQL/Django tests use a provider transport
  fixture, not real capture. Core issuance, stop/drain, bounded native spool
  and durable media delivery must be integrated before enabling this path.

- Correlate authenticated RTC observations to exact media issuance, connection
  SIDs and stable track epochs behind the existing opt-in flag. Quarantine
  contradictory joins/token reuse, retain missing-join candidates, and never
  reopen terminal epochs on late delivery. Add migration 0041 and signed
  HTTP/PostgreSQL tests; correlation is not capture permission.

- Journal authenticated participant/track LiveKit webhooks for canonical rooms
  behind the disabled-by-default media binding flag. Preserve late facts,
  deduplicate exact retries, reject conflicting event IDs, and commit before
  acknowledgement. Add migration 0040 and signed HTTP/PostgreSQL regressions;
  this inbox is not capture authorization or proof of complete media coverage.

- Add an opt-in media token issuance journal for the exact host/guest grant and
  session, persisted before returning a signed RTC token. Keep the flag off by
  default; the opaque token marker is not a recording permission or proof of a
  captured RTC connection. Add migration 0039 and isolated ORM/route/rollback
  regressions.

- Keep the durable host roster reference aligned with the actual RTC token
  subject after disconnect; preserve distinct identities with identical display
  names. This does not turn roster metadata into capture-session authority or
  qualify the native application pipeline.

- Add a bounded read-only native EVENT-playlist spool preflight and 13
  local-file regressions; refuse unsafe/incomplete inputs and keep snapshot,
  authority, durability and ASR readiness distinct. No production capture
  activation or remote-storage qualification is implied.

- Add a frozen offline 88-case window-defect calibration with explicit
  uncertainty and bounded exclusive reports. Reject this diagnostic for
  speech-completeness qualification after codec-only false alarms and missed
  known edits; keep all thresholds and production behavior unchanged.
- Add a bounded read-only SDK fragment/receipt auditor to the isolated capture
  bench; reconcile local PCM hashes, sizes, source sessions and sequence
  intervals, with explicit refusal and separate temporal diagnostics.
  Historical copy consistency is not speech completeness, remote durability or
  production qualification.
- 2026-09-07: Add a guarded recorder-free publisher control and avoid redundant
  cleanup scheduling for already-terminal source tasks, with cancellation/error
  regression tests. Preserve failed runtime evidence and unchanged100ms
  validity limits; leave provider, product and deployment behavior unchanged.
- Preserve bounded last-frame publisher timings in the isolated capture bench
  to distinguish observed capture acknowledgements from Python scheduling
  delay, without changing audio validity thresholds or claiming native
  reception timestamps.
- Require the isolated container-SFU bench to return its HTTP health response
  before starting trials; a published Docker TCP port alone no longer admits an
  unready server. Keep the fifteen-second readiness budget and all
  capture/resource thresholds unchanged.
- Add an offline fixed-excerpt AAC calibration that falsifies direct use of the
  PCM similarity score as speech coverage; retain exact mutations and
  codec/timing diagnostics without changing thresholds or rejecting either
  capture engine.
- Prepare a paired two-source French native/SDK comparison with equal publisher
  buffers and container-SFU topology, exact two-job admission and bounded
  private HLS readback; offline checks do not certify speech completeness and
  media execution awaits network authorization.
- Add a separately guarded private-container SFU/native capture probe, fixed
  isolation checks and bounded redacted logs; keep its short tonal connectivity
  result separate from speech completeness, comparative cost and production
  capacity.
- Constrain the isolated capture-bench SFU to verified loopback UDP/HTTP,
  refuse unknown or stale socket visibility, and fix a guardian
  clock-before-heartbeat-read race without weakening resource or freshness
  thresholds.
- Add a pinned, sample-indexed French speech profile to the isolated guarded
  SDK bench; preserve partial publication evidence through repeated
  cancellation, reject blocking corpus inputs, and measure a real two-source
  120-second capture without claiming calibrated completeness or production
  capacity.
- Reject legacy tonal coverage as a speech-completeness certificate after exact
  PCM counterexamples; keep smoke results separate and preserve the calibration
  evidence without changing qualification thresholds.
- Run a fresh SDK-only capture bench under the independent guardian, with
  measured Docker writable layers, source-process admission and terminal
  receipts; verify two real tonal tracks and exact cleanup while leaving spoken
  coverage, native comparison, ASR and capacity unqualified.
- Bind capture-bench container admission to a conforming measured batch, add a
  constrained native Docker bootstrap probe, and verify one real idle
  container's startup and exact cleanup; media/ASR/capacity qualification
  remains pending.
- Preserve capture-bench SDK terminal CPU through a sole wait4 reaper,
  identity-bound immutable receipts and strict terminal freshness; verify
  harmless normal/SIGKILL process flows without claiming media or cost
  qualification.
- Add a private ownership registry, identity-checked cleanup and an independent
  capture-bench guardian with bounded concurrent probes; media-launch
  integration and terminal resource accounting remain pending.
- Bound trial-child combined output and guarantee timed TERM/KILL cleanup
  through timeout or repeated cancellation; descendant registration remains
  pending.
- Separate mandatory qualification safety gauges from incomplete cost counters;
  add bounded read-only host/process and Docker daemon probes without claiming
  an operational watchdog.
- Isolate the comparison-bench SDK collector from publishers with bounded
  private IPC and separate CPU/RSS accounting; real media qualification remains
  pending.
- Reject non-finite measurements and empty crash evidence in the isolated media
  comparison evaluator.
- Add tested, pure resource-safety decisions for the capture qualification
  bench; runtime watchdog integration remains pending.
- Bound capture-bench measurement history with append-only journals and online
  aggregation; retain before/after object inventories without per-sample full
  listings.
- Add an exclusive local French speech fixture builder with reference texts,
  WAV digests, overlap windows and final phrases; media capture and ASR
  qualification remain pending.
- 🐛(backend) persist guest display names for speaker evidence roster
  fallbacks
- 🐛(backend) redirect Mastrao host handoffs to the configured frontend room
  origin
- 🐛(frontend) proxy Mastrao handoff routes from the local production
  frontend
  across backend restarts
- 🐛(backend) bind speaker evidence labels and fresh capture windows
- 🐛(backend) seal and drain speaker evidence artifact replay sidecars
- 🐛(backend) refresh speaker evidence artifact receipts on replay
- 🐛(agent) bound speaker evidence artifact exports
- 🐛(backend) recover and stop speaker evidence collector dispatches
- 🔐(agent) keep speaker evidence free of chat and identities
- 🐛(backend) keep lifecycle projection responses uncacheable
- 🐛(frontend) resume interrupted meeting closure from the lobby
- 🐛(frontend) keep historical room slugs joinable
- 🐛(frontend) wait for canonical room authority without creating the room
- 🐛(frontend) fence canonical room closure before egress
- 🐛(frontend) keep the post-meeting screen stable across reloads
- 🐛(backend) keep Gateway recovery and terminal cleanup monotonic
- 🐛(backend) recover a durable Gateway result after a lost response
- 🐛(docker) keep the non-root frontend dependency stage writable
  without BuildKit
- 🐛(backend) persist the managed-provider rate-limited attempt state
  in migration 0036
- 🐛(backend) keep the v2 ASR catalog to the two paid profiles
- 🐛(backend) drop the redundant Gateway refusal re-raise
- 🐛(backend) honor Retry-After and keep the absolute 429 deadline
- 🐛(backend) add dispatch cleanup_pending and replay ACK after recovery
- 🐛(backend) require exact provider:model on paid recovery engines
- 🐛(backend) treat provider 429 as a bounded retry, not unknown
- 🐛(backend) catch pipeline failures before typed pre-egress retries
- 🐛(backend) refuse substituted recovery before binding the result
- 🐛(backend) stream-bound Gateway responses and retry a failed ACK
- 🐛(backend) finish recovery cleanup before completing dispatch
- 🐛(backend) ack Gateway transcripts after Meet persists them
- 🐛(backend) retry proven pre-egress failures before notifying Core
- 🐛(backend) bind recovery by attempt key and succeed after Core accept
- 🐛(backend) re-check recording authority before Gateway send and commit
- 🐛(backend) extract 16 kHz FLAC so 30 and 60 minute meetings stay
  under 25MB
- 🐛(backend) refuse real ASR without provider, model, token and
  qualification
- 🐛(backend) delete durable transcript recovery after Core outcome or revoke
- 🐛(backend) replay a persisted Gateway result after a paid sending crash
- 🐛(backend) keep the first-checksum overwrite proof from signing Core
  receipts
- 🐛(backend) format provider-attempt modules for the recording quality gate
- 🐛(backend) add provider-attempt docstrings for the recording quality gate

### Added

- 🔐(all) exchange fragment-safe durable host invitations for the existing
  short host handoff and session-bound grant

- 🔒️(ci) scope the Meet OIDC staging plan to the web API #32

- ⚗️(agent) durably mirror shadow microphone batches to isolated
  S3-compatible
  storage
- ✨(frontend) return verified Mastrao hosts to the freshly authorized
  Platform
  meeting
- 🔐(backend) authorize each managed-provider audio egress through Core, bind
  recover-only replay and preserve v2 provider provenance
- ✨(backend) accept consent-bound v2 ASR profiles beside draining v1 jobs
- ✨(backend) allow immutable transcript runs to share one recording
- 🔐(backend) add durable provider-attempt state, object-save recovery
  and a dedicated mastrao-transcription Celery worker
- 🔐(backend) freeze the first pending transcript artifact and delete a
  losing object after Core failure
- 🔐(backend) send only the durable transcription callback chosen under lock
- 🔐(backend) converge a late Core failure callback to available when
  the artifact already won
- 📝(backend) document that 0029/0030 never shipped on main so no
  APPLIED/FAILED backfill is required
- 🔐(backend) converge refused transcription callbacks from Core
  outcomes without republishing
- 📝(backend) back off due transcription dispatches with SKIP LOCKED
  reservation
- 🔐(helm) route public /recordings to backend on every host
- 📝(backend) produce canonical consent-bound transcript artifacts with
  strict ASR validation
- ✨(frontend) collect a distinct recoverable transcription decision
  before media entry
- 🚀(helm) add secret-safe staging and production LiveKit Egress overlays
- 🔐(backend) consume short Mastrao host handoffs into session-bound
  media grants
- 🔐(backend) redeem canonical guest invitations into anonymous
  room-bound lobby grants
- 🔐(backend) enforce canonical recording consent before issuing media grants
- 📹(backend) reconcile one room-composite recording and finalized MP4
  artifact
- ✨(frontend) add the fragment-safe Mastrao guest invitation landing flow
- ✨(frontend) add accessible recording consent and active-capture controls

### Changed

- 🎨(frontend) apply Mastrao semantic colors, Arial and rounded controls
- 🎨(frontend) brand the carousel and Keycloak login with Mastrao assets

- ✨(frontend) generate Panda styles before the consent test so CI can
  resolve styled-system
- 📝(backend) force fake ASR when emitting the provider-free
  qualification artifact
- 🚀(backend) persist ASR artifacts before Core notification and retry
  callbacks without re-running ASR
- 🚀(backend) store transcription dispatch in the database instead of
  treating cache as delivery proof
- 🔒️(backend) require Celery when transcription is enabled in
  deployable environments
- 🔐(backend) treat artifact callbacks before Core submit confirmation
  as retryable
- 🚀(backend) enqueue transcription completion on Celery so submit HTTP
  returns the signed receipt immediately
- 🔐(backend) bind transcript objects to the authorized transcription
  and delete them when Core refuses a deleted-recording callback
- ✨(frontend) show the dedicated transcription notice when recording
  is already accepted
- 🔐(backend) preserve recording-only access after transcription refusal
- 🔒️(backend) scrub transcription capabilities and receipts from error
  telemetry
- 🔒️(backend) split new recording starts from emergency
  artifact-access shutdown
- 🔒️(backend) revoke prepared downloads when emergency artifact access
  closes
- 🩺(backend) isolate recording reconciliation failures during bounded
  drain batches
- 🩺(backend) rotate poison recording items behind the bounded drain queue
- 🚀(helm) harden recording reconciliation scheduling for rollout and
  rollback
- 🔐(helm) bind secret-safe Meet and Egress overlays through trusted handoffs
- 🔒️(backend) distinguish pseudonymous Mastrao hosts from
  non-interactive room owners
- 🔒️(backend) require Core-confirmed guest admission before minting
  participant media tokens
- 🔒️(backend) stream recording artifacts through single-use
  session-bound access

### Fixed

- 🐛(backend) install the pinned ffmpeg runtime required for transcript
  audio extraction
- 🐛(backend) seed the CSRF cookie during host handoff so the first
  consent mutation is accepted
- 🐛(backend) isolate pytest-xdist cache and session keys so parallel
  workers cannot drop each other

## [1.26.0] - 2026-08-12

### Added

- 📈(frontend) capture media diagnostics on media errors
- ✨(frontend) add an audio gauge to the microphone select menu
- ✨(frontend) add a sound tester to the output select menu
- ✨(frontend) prompt for permissions when toggling a denied device
- ⚗️(frontend) capture console.error in PostHog
- 📈(frontend) snapshot media devices on the happy path
- 🚸(frontend) guide users when the OS blocks browser media access
- ✨(frontend) add a silent-microphone watcher on join and room screens

### Changed

- ♻️(frontend) encapsulate error tracking behind a telemetry module
- ♻️(frontend) encapsulate PostHog capture calls in the telemetry module
- 🔧(frontend) sync persisted device ids with the actual selected devices
- 💄(frontend) hide the ProConnect button on narrow viewports
- ♻️(frontend) prefer captureMediaEvent over reportError when no-op

### Fixed

- 🐛(frontend) drop exact deviceId constraint on dynamic track creation
- 🐛(frontend) fix permission store regression
- 🐛(frontend) handle missing device errors gracefully
- 🐛(frontend) display the meeting id in the join screen page title

## [1.25.2] - 2026-08-06

### Fixed

- 🐛(frontend) serve MediaPipe assets under a versioned path
- 🐛(frontend) harmonize cache configuration for MediaPipe assets

## [1.25.1] - 2026-08-06

### Fixed

- 🚑️(frontend) fix background crash from MediaPipe WASM version mismatch

## [1.25.0] - 2026-08-05

### Added

- ✨(backend) add signed idempotent Mastrao room admission
- ✨(summary) report exception type in failure analytics
- ✨(frontend) add configurable documentation menu item
- ✨(frontend) allow promoting authenticated participants
- ✨(frontend) introduce an "unauthenticated" participant badge
- ✨(backend) add roomkit viewset to start a room without WebRTC join
- ✨(frontend) let users set default configuration for generated links
- ✨(frontend) expose media state to external gateways
- ✨(frontend) add connection test feature
- ✨(sdk) allow passing a background color to the calendar iframe
- ✨(sdk) add a room configuration popup from CreateMeetingButton

### Changed

- ⬆️(frontend) upgrade @mediapipe/tasks-vision from 0.10.14 to 0.10.35
- ⬆️(frontend) upgrade i18next from 26.3.1 to 26.3.6
- ⬆️(frontend) upgrade posthog-js from 1.391.2 to 1.395.0
- ⬆️(frontend) upgrade @tanstack/react-query from 5.101.0 to 5.101.1
- ⬆️(frontend) upgrade livekit-client from 2.19.2 to 2.20.0
- ⚡️(frontend) limit unnecessary re-renders #1510
- 📝(legal) update terms of service
- 💄(frontend) render Avatar initials in uppercase
- 💄(frontend) improve participant name rendering in the list
- 🚚(backend) rename TelephonyService to SIPManagement
- ⬆️(dependencies) update python dependencies

### Fixed

- 🐛(transcription) fix silent bug in speaker assignment
- 🐛(summary) extend tasks auto retry logic
- 🐛(summary) properly detect when failure webhook should be sent
- 🐛(backend) preserve recording metadata when updating room access
- 🐛(backend) allow any string as sub in the API serializer
- 🐛(frontend) fall back to user.full_name on request-entry
- 🚸(frontend) show two initials in the Avatar when possible
- 🩹(all) clear the SonarCloud reliability finding and the lint debt
- 🐛(frontend) stop the installed app reopening the room it came from
- 🐛(backend) serialize lazy title in summary payload
- 💄(frontend) show pointer cursor on interactive switches
- 🐛(frontend) fix icon centering in the Switch primitive
- 🐛(frontend) keep Unicode initials intact in avatar
- 🐛(frontend) prevent concurrent settings updates from overwriting
  each other

## [1.24.0] - 2026-07-21

### Added

- ✨(backend) allow searching the recording admin table by owner email
- ✨(frontend) add participant color gradient when camera is off #1490
- ✨(all) allow forcing SSO display name for authenticated users
- ➕(frontend) install vite-plugin-static-copy for MediaPipe WASM assets
- ✨(addon) show add-in tools when creating meetings in shared calendars

### Changed

- 🗑️(settings) deprecate SUMMARY_SERVICE_VERSION=1
- ⬆️(mail) update mjml to v5 and @html-to/text-cli
- 🚸(frontend) initialize the join input name with the persisted full name
- ♻️(frontend) refactor background processors to use the new API
- ♻️(frontend) inline model weights to avoid loading them from remote
- ♻️(frontend) inline MediaPipe WASM modules to avoid loading from remote
- ⬆️(frontend) upgrade posthog-js from 1.387.0 to 1.391.2
- ⬆️(frontend) upgrade react-stately from 3.47.0 to 3.48.0
- ⬆️(frontend) upgrade react-aria from 3.49.0 to 3.50.0
- ⬆️(frontend) upgrade react-aria-components from 1.18.0 to 1.19.0

### Fixed

- 🩹(backend) identify externally provisioned users to PostHog
- 🐛(backend) fix info panel crash for unregistered rooms
- ♿️(frontend) focus side panel container on open #1452
- 🐛(summary) whisper call error handling

## [1.23.0] - 2026-07-08

### Added

- ✨(backend) extend analytics module to support feature flags
- ✨(backend) implement feature flags in Posthog analytics backend
- ✨(agents) report errors to Sentry for all LiveKit agents

### Changed

- ⬆️(agents) upgrade to python 3.14 slim
- ⬆️(dependencies) update python dependencies
- 💥(summary) remove v1 related code #1362
- ✨(meet) use compatible with summary v2 #1362
- ♻️(backend) refactor analytics backend from Protocol to abstract class
- 🔥(summary) remove call to summary enabled feature flag
- ♻️(frontend) wrap MuteEveryoneButton with AdminOrOwnerOnly
- ⬆️(frontend) upgrade livekit-client from 2.19.0 to 2.19.2
- ⬆️(frontend) upgrade posthog-js from 1.386.5 to 1.387.0
- ⬆️(frontend) upgrade @tanstack/react-query from 5.100.14 to 5.101.0
- ⬆️(frontend) update the frontend build image to Node 22
- 🔒️(frontend) update docker image to nginx-unprivileged:1.30.3-alpine3.23
- ✨(summary) more precise analytics events

### Fixed

- 🚀(front) fix frontend build failure
- 🐛(makefile) fix args in make test
- 🩹(backend) fix case-insensitive email deduplication in merge command
- 🐛(summary) support media files with bad streams #1478

## [1.22.0] - 2026-07-03

### Added

- ✨(frontend) cap and paginate tiles in picture-in-picture #1383
- 📝(docs) document rebranding the favicon via a volume mount #1443
- ✨(backend) add command to clean pending and deleted files
- 🧱(helm) run clean files command as cronjob
- ✨(backend) add fallback to save recordings without S3/MinIO webhooks
- 🩹(frontend) enable screen share button in PiP #1458
- 🐛(backend) support unencoded S3 notification object keys #1455
- ✨(frontend) prioritize screen share in picture-in-picture layout #1467

### Changed

- ✨(summary) generalized stt api call #1420
- ♻️(env) refactor env variables handling
- 🚸(frontend) use "Advanced" instead of "Premium" in the sidepanel
- ♿️(frontend) make fullscreen share warning keyboard accessible #1459
- ⬆️(summary) update docker alpine to 3.24 & ffmpeg to 8.1.2 #1471

### Fixed

- 🛂(backend) reject user access tokens on the API
- 🩹(helm) fix Helm ingress rendering when passing multiple hosts

## [1.21.0] - 2026-06-15

### Added

- ✨(frontend) allow disabling silent login via a URL parameter
- ✨(frontend) allow hiding the login button via a URL parameter
- ✨(summary) add optional satisfaction survey footer

### Changed

- ✨(frontend) enhance noise reduction with BBBA audio processing pipeline
- 🚸(frontend) mute join notification sound in larger rooms
- 🚸(frontend) mute participants by default when joining a large meeting

### Fixed

- 🐛(frontend) fix metadata agent collector enabled check

### Fixed

- ♿️(frontend) improve accessibilty of the Effects panel #1401

## [1.20.0] - 2026-06-12

### Changed

- ♻️(addon) improve Outlook add-on: i18n support, feedback link,
  smarter link
- ⬆️(frontend) upgrade react-i18next from 15.1.1 to 17.0.8

### Fixed

- 🐛(frontend) fix noise reduction left-channel-only audio

## [1.19.0] - 2026-06-04

### Added

- ✨(backend) add file specific admin #1387

### Changed

- 🐛(agents) fix bug when closing metadata-collector
- ⬆️(dependencies) update python dependencies
- ⬆️(frontend) update js dependencies
- ♻️(agents) replace deprecated room options API

### Fixed

- 🔇(summary) make ffmpeg quiet #1404
- 🔒️(backend) prevent accessing files if they are not ready #1395
- # ⬆️(backend) upgrade idna to >=3.15 to address CVE-2026-45409

## [1.18.0] - 2026-06-03

### Added

- 🔧(backend) backport logging configuration from docs
- 🧑‍💻(backend) add management command to merge duplicate users
- 👷(helm) add Kubernetes job for duplicate user merge command

### Fixed

- 🐛(backend) prevent duplicate pending users on concurrent requests
- 🔒️(backend) prevent file change post checks #1377

## [1.17.0] - 2026-05-31

### Added

- ✨(fullstack) allow participants to mute others based on room configuration
- ✨(frontend) add synchronizer for room metadata updates
- ✨(frontend) make reaction toolbar responsive on small viewports
- ✨(frontend) enable reactions on mobile devices
- ✨(frontend) introduce picture-in-picture meeting
- ✨(backend) add core.recording.event.parsers.S3Parser
- ✨(summary) extended support for all video / audio files #1358

### Changed

- ♻️(fullstack) simplify source serialization
- ✨(backend) expose room configuration to all API consumers
- 🩹(frontend) improve reaction toolbar centering with dynamic positioning
- 🚀 (paas) remove buildpack requirements.txt to use the new uv.lock #1349
- ✨(backend) allow room configuration and access level via external api #1260
- ♻️(backend) prefix Swagger routes with /api

### Fixed

- 🩹(backend) fix swagger and redoc documentation URLs

## [1.16.0] - 2026-05-13

### Added

- 🔒️(backend) add validation of Room.configuration
- ✨(helm) add support multiple transcribe worker / endpoint #1247
- ✨(backend) make LiveKit Egress recording encoding configurable #1288
- ✨(summary) add speaker-to-participant assignment

### Changed

- ♻️(summary) change tasks endpoint signature
- ⬆️(dependencies) update urllib3 to v2.7.0 [SECURITY]
- 🧑‍💻(agents) use `uv` for package management
- ✨(summary) improve speaker-to-participant assignment

### Fixed

- ♻(frontend) standardize role terminology across localizations
- 🐛(backend) make start-recording atomic and fault-tolerant
- 🔒️(frontend) room ids are generated with non-cryptographic rand
- ⬆️(mail) fix dependencies not having resolved or integrity field #1321
- 🐛(summary) complete webm support #1328
- 🐛(backend) add link to "Open" text in recording email
- 🩹(frontend) fix spacing regression in mobile control bar

## [1.15.0] - 2026-04-30

### Added

- ✨(backend) add metadata collection of VAD, connection and chat events
- ✨(backend) introduce add-ons authentication backend
- 💬(backend) clarify french transcription audio download link text #1299
- 🚧(addons) introduce initial Microsoft Outlook add-in support (alpha)
- 🔧(backend) add setting to toggle application token exchange mechanism
- ✨(backend) support add-ons authentication in external viewset

### Fixed

- 🐛(summary) support webm #1290
- ⬆️(backend) bump django-lasuite to v0.0.26
- 🩹(frontend) use a more standard (quality) rating scale
- 🩹(frontend) fix access control for screen recording feature flag
- 🩹(frontend) fix reconnect loop caused by connectionObserverStore updates

## [1.14.0] - 2026-04-16

### Added

- 🔒️(helm) Add pod and container securityContext #1197
- ✨(summary) add routes v2 for async STT and summary tasks #1171
- ✅(backend) add unit tests for JwtTokenService #1232

### Changed

- ⬆️(backend) bump lodash from 4.17.23 to 4.18.1 in /src/mail
- ⬆️(frontend) bump hono from 4.12.8 to 4.12.12 in /src/frontend
- ⬆️(backend) bump pygments from 2.19.2 to 2.20.0 in /src/backend
- ♻️(backend) use Authorization header for LiveKit token authentication
- 🥅(backend) refine Twirp error handling for participant operations
- ✨(summary) allow more file extensions #1265
- ♿️(frontend) refocus reactions toolbar with ctrl+shift+e is
  activated #1262
- ♿️(frontend) set an explicit document title on recording download
  page #1261
- ♿️(frontend) add customizable accessibility fonts #1270

### Fixed

- ⬆️(dependencies) update aiohttp to v3.13.4 [SECURITY]
- ⬆️(dependencies) update vite to v7.3.2 [SECURITY]
- ⬆️(dependencies) update django to v5.2.13 [SECURITY]
- 🔒(backend) rely on backend to allow participant update their metadata
- 🐛(summary) fix failure webhook notification #1233
- 🐛(summary) relax whisperX payload format #1233
- ⬆️(backend) upgrade dependencies to fix Pillow CVE-2026-40192
- ⬆️(frontend) upgrade frontend image to Alpine 3.23 to address CVEs

## [1.13.0] - 2026-03-31

### Changed

- ⬆️(dependencies) update python dependencies
- ♿️(frontend) add explicit region for call controls #1216
- ♿️(frontend) improve accessibility of the reaction toolbar #1216
- ♿️(frontend) enhance sidepanel navigation accessibility #1216

### Fixed

- 🔒️(backend) fix email disclosure in room invitation endpoint #1200
- 🐛(backend) fix regression in update-participant endpoint #1204

## [1.12.0] - 2026-03-24

### Changed

- ♻️(backend) configurable SESSION_ENGINE #1038 #1154
- ♿️(frontend) fix sidepanel accessibility aria-label #1182
- ♿️(frontend) fix more tools heading hierarchy #1181
- ♿️(fronted) improve button descriptions for More tools actions #1184
- 💄(spinner) enforce spinner height #1183
- 💄(custom-background) add upload indicator with preview #1183
- ♿️(backend) improve logo accessibility in recording email
  notification #1092
- ♿️(summary) improve accessibility of transcription download link #1187
- 💄(frontend) show OS-specific shortcut in participant tile hint #1193
- ⬆️(frontend) bump flatted from 3.3.1 to 3.4.2 in /src/frontend #1188
- ⬆️️️(frontend) bump undici from 6.23.0 to 6.24.1 in /src/frontend
- ⬆️️️(frontend) bump hono from 4.12.2 to 4.12.7 in /src/frontend
- ⬆️️️(frontend) bump dompurify from 3.3.1 to 3.3.2 in /src/frontend

### Fixed

- 🐛(frontend) disable personal custom background while deleting #1183
- 🐛(frontend) auto-select new custom background when not logged in #1183
- 🐛(frontend) fix device selection not applying during conference #1156

## [1.11.0] - 2026-03-19

### Added

- ✨(helm) support celery with our Django backend #1124
- ✨(helm) support ingress for custom background image #1124
- ✨(backend) add authenticated user rate throttling on request-entry #1129
- ✨(backend) expose `is_active` field for Application in Django admin #1133
- ✨(file-upload) disable by default & limit count by user #1141
- ✨(frontend) custom background #1067

### Changed

- ♿️(frontend) Caption text size setting for accessibility #1062
- ♿️(frontend) sync html lang attribute with i18n for screen readers #1111
- ♿️(frontend) improve MoreLink a11y and UX on home page #1112
- ♿️(frontend) improve chat toast a11y for screen readers #1109
- ♿️(frontend) improve ui and aria labels for help article links #1108
- 🌐(frontend) improve German translation #1125
- 🔨(python-env) migrate meet main app to UV #1120
- ♻️(backend) align Application model field with `is_active`
  convention #1133
- 🔐(backend) avoids revealing the inactive status of an application #1135
- ⚡️(helm) reduce initialDelaySeconds and add periods seconds #1139
- 🔒️(backend) avoid information exposure through exception messages #1144
- ⬆️(dependencies) update PyJWT to v2.12.0 [SECURITY] #1151
- 📌(agents) unpin OpenSSL and related dependencies #1167
- ♿️(frontend) add caption font and background color customization #1122

### Fixed

- 🐛(frontend) fix hand icon and queue position alignment and position #1119
- 🩹(backend) add page_size to pagination for room endpoints #1131
- 🐛(backend) refactor lobby throttling to use participant id #1129
- 🩹(backend) ignore non-recording uploads in storage webhook handler #1142
- 🐛(frontend) fix dimension mismatch in BackgroundCustomProcessor #1116

## [1.10.0] - 2026-03-05

### Changed

- 🔒️(backend) enhance API input validation to strengthen security #1053
- 🦺(backend) strengthen API validation for recording options #1063
- ⚡️(frontend) optimize few performance caveats #1073
- 🔒️(helm) introduce a dedicated Kubernetes Ingress for
  webhook-livekit #1066
- ⬆️(deps) bump rollup from 4.44.2 to 4.59.0 in /src/frontend #1088

### Fixed

- 🐛(migrations) use settings in migrations #1058
- 💄(frontend) truncate pinned participant name with ellipsis on
  overflow #1056
- ♿(frontend) prevent focus ring clipping on invite dialog #1078
- ♿(frontend) dynamic tab title when connected to meeting #1060
- 🩹(frontend) remove incorrect reference to ProConnect on the prejoin #1080
- ✨(frontend) add Ctrl+Shift+/ to open shortcuts settings #1050
- ♿(frontend) announce selected state to screen readers #1081
- 💄(frontend) truncate long names with ellipsis in reaction overlay #1099

### Added

- ✨(backend) add file upload feature #1030

## [1.9.0] - 2026-03-02

### Added

- 👷(docker) add arm64 platform support for image builds
- ✨(summary) add localization support for transcription context text

### Changed

- ♻️(frontend) replace custom reactions toolbar with react aria
  popover #985
- 🔒️(frontend) uninstall curl from the frontend production image #987
- 💄(frontend) add focus ring to reaction emoji buttons
- ✨(frontend) introduce a shortcut settings tab #975
- 🚚(frontend) rename "wellknown" directory to "well-known" #1009
- 🌐(frontend) localize SR modifier labels #1010
- ⬆️(backend) update python dependencies #1011
- ♿️(frontend) fix focus ring on tab container components #1012
- ♿️(frontend) upgrade join meeting modal accessibility #1027
- ⬆️(python) bump minimal required python version to 3.13 #1033
- ♿️(frontend) improve accessibility of the IntroSlider carousel #1026
- ♿️(frontend) add skip link component for keyboard navigation #1019
- ♿️(frontend) announce mic/camera state to SR on shortcut toggle #1052

### Fixed

- 🩹(frontend) fix German language preference update #1021

## [1.8.0] - 2026-02-20

### Changed

- 🔒️(agents) uninstall pip from the agents image
- 🔒️(summary) switch to Alpine base image
- 🔒️(backend) uninstall pip in the production image

### Fixed

- 🔒️(agents) upgrade OpenSSL to address CVE-2025-15467
- 📌(agents) pin protobuf to 6.33.5 to fix CVE-2026-0994

## [1.7.0] - 2026-02-19

### Added

- ✨(frontend) expose Windows app web link #976
- ✨(frontend) support additional shortcuts to broaden accessibility

### Changed

- ✨(frontend) add clickable settings general link in idle modal #974
- ♻️(backend) refactor external API token-related items #1006

## [1.6.0] - 2026-02-10

### Added

- ✨(backend) monitor throttling rate failure through sentry #964
- 🚀(paas) add PaaS deployment scripts, tested on Scalingo #957

### Changed

- ♿️(frontend) improve spinner reduced‑motion fallback #931
- ♿️(frontend) fix form labels and autocomplete wiring #932
- 🥅(summary) catch file-related exceptions when handling recording #944
- 📝(frontend) update legal terms #956
- ⚡️(backend) enhance django admin's loading performance #954
- 🌐(frontend) add missing DE translation for accessibility settings

### Fixed

- 🔐(backend) enforce object-level permission checks on room endpoint #959
- 🔒️(backend) add application validation when consuming external JWT #963

## [1.5.0] - 2026-01-28

### Changed

- ♿️(frontend) adjust visual-only tooltip a11y labels #910
- ♿️(frontend) sr pin/unpin announcements with dedicated messages #898
- ♿(frontend) adjust sr announcements for idle disconnect timer #908
- ♿️(frontend) add global screen reader announcer#922

### Fixed

- 🔒️(frontend) fix an XSS vulnerability on the recording page #911

## [1.4.0] - 2026-01-25

### Added

- ✨(frontend) add configurable redirect for unauthenticated users #904

### Changed

- ♿️(frontend) add accessible back button in side panel #881
- ♿️(frontend) improve participants toggle a11y label #880
- ♿️(frontend) make carousel image decorative #871
- ♿️(frontend) reactions are now vocalized and configurable #849
- ♿️(frontend) improve background effect announcements #879

### Fixed

- 🔒(backend) prevent automatic upgrade setuptools
- ♿(frontend) improve contrast for selected options #863
- ♿️(frontend) announce copy state in invite dialog #877
- 📝(frontend) align close dialog label in rooms locale #878
- 🩹(backend) use case-insensitive email matching in the external api #887
- 🐛(frontend) ensure transcript segments are sorted by their timestamp #899
- 🐛(frontend) scope scrollbar gutter override to video rooms #882

## [1.3.0] - 2026-01-13

### Added

- ✨(summary) add dutch and german languages
- 🔧(agents) make Silero VAD optional
- 🚸(frontend) explain to a user they were ejected

### Changed

- 📈(frontend) track new recording's modes
- ♿️(frontend) improve accessibility of the background and effects menu
- ♿️(frontend) improve SR and focus for transcript and recording #810
- 💄(frontend) adjust spacing in the recording side panels
- 🚸(frontend) remove the default comma delimiter in humanized durations

### Fixed

- 🐛(frontend) remove unexpected F2 tooltip when clicking video screen
- 🩹(frontend) icon font loading to avoid text/icon flickering

## [1.2.0] - 2026-01-05

### Added

- ✨(agent) support Kyutai client for subtitle
- ✨(all) support starting transcription and recording simultaneously
- ✨(backend) persist options on a recording
- ✨(all) support choosing the transcription language
- ✨(summary) add a download link to the audio/video file
- ✨(frontend) allow unprivileged users to request a recording

### Changed

- 🚸(frontend) remove the beta badge
- ♻️(summary) extract file handling in a robust service
- ♻️(all) manage recording state on the backend side

## [1.1.0] - 2025-12-22

### Added

- ✨(backend) enable user creation via email for external integrations
- ✨(summary) add Langfuse observability for LLM API calls

## [1.0.1] - 2025-12-17

### Changed

- ♿(frontend) improve accessibility:
- ♿️(frontend) hover controls, focus, SR #803
- ♿️(frontend) change ptt keybinding from space to v #813
- ♿(frontend) indicate external link opens in new window on feedback #816
- ♿(frontend) fix heading level in modal to maintain semantic hierarchy #815
- ♿️(frontend) Improve focus management when opening and closing chat #807
