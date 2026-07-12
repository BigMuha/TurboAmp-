# Turbo Amp

A full-device audio + video player built in Kotlin/Jetpack Compose with a
software 12-band EQ, preamp, bass boost, adjustable buffering, adjustable
bitrate ceiling, a visualizer, tiered subscriptions, and per-user Google
Drive cloud backup.

## What's built

- **Library scan**: `data/MediaScanner.kt` queries MediaStore for every
  audio *and* video file on the device (not just app-added files), so
  Turbo Amp works as a general-purpose media player.
- **12-band EQ + preamp**: `audio/EqualizerAudioProcessor.kt` is a custom
  Media3 `AudioProcessor` running 12 software biquad peaking filters
  (31Hz–16kHz) plus an independent preamp gain stage, wired into ExoPlayer
  via `player/TurboAmpRenderersFactory.kt`.
- **Bass boost**: `audio/AudioEffectsManager.kt` drives the platform
  `BassBoost` effect (hardware DSP where available) and also nudges the
  two lowest EQ bands for a combined effect.
- **Visualizer**: platform `Visualizer` effect feeding a Compose `Canvas`
  waveform (`ui/VisualizerView.kt`).
- **Buffering & bitrate**: `player/BufferAndBitrate.kt` defines four
  buffer presets (Low latency → Maximum) and four bitrate ceilings, both
  switchable live in Settings.
- **Subscriptions**: `billing/SubscriptionTier.kt` defines Free / Plus /
  Pro / Ultra tiers, each unlocking more Drive backup capacity. Play
  Billing wiring (the actual purchase flow) is stubbed — `SubscriptionTier
  .FREE` is hardcoded in `MainActivity.kt` where it says `// TODO`.
- **Cloud backup**: `cloud/CloudBackupManager.kt` signs the user into
  their own Google account and backs their library up into a "Turbo Amp
  Backup" folder in *their* Drive — not a company-owned bucket.

## Before this builds and runs

1. Open the folder in Android Studio (Koala or newer). It'll sync Gradle
   automatically.
2. **Google Drive backup requires your own OAuth client**: go to
   [Google Cloud Console](https://console.cloud.google.com), create a
   project, enable the Drive API, and create an OAuth 2.0 Android client
   ID using package name `com.brian.turboamp` and your app's SHA-1 signing
   fingerprint (get it via `./gradlew signingReport` once you've set up a
   signing key). Without this, sign-in will fail.
3. Build a signed release bundle (`Build > Generate Signed Bundle`) when
   you're ready to upload to Play Console.

## Publishing to Google Play

1. Create a Play Console developer account ($25 one-time fee) if you don't
   have one yet.
2. Create the app listing, upload a signed `.aab`, fill out the Data
   Safety form (you'll need to disclose that the app accesses media files
   and, for paid tiers, connects to Google Drive with user consent).
3. In **Monetize > Products > Subscriptions**, create three subscription
   products matching the product IDs in `SubscriptionTier.kt`:
   `turboamp_plus_monthly`, `turboamp_pro_monthly`, `turboamp_ultra_monthly`.
4. Complete the standard content rating questionnaire and privacy policy
   URL (you'll need to host one — happy to draft it).

## Revenue split — important limitation

Google Play pays subscription revenue into **one** bank account tied to
your developer account. It does not support splitting a single payment
across multiple people automatically. `billing/RevenueSplitConfig.kt`
just records the agreed percentages so whoever manages the books can
reconcile payouts manually, or so a future backend can automate transfers
via something like Stripe Connect. When the split ratio is decided, edit
the `recipients` list in that file.

## Known rough edges to polish next

- `player/PlaybackService.kt` currently builds its own `ExoPlayer`
  instance separate from the one in `PlayerViewModel` — for full
  background/lock-screen control they should share one player instance.
  This is a straightforward next step, not a redesign.
- The vertical EQ band sliders use a simple `rotate(-90f)` on a standard
  Slider, which works but doesn't perfectly resize its layout bounds —
  fine for testing, worth a custom vertical-slider composable for a
  polished release.
- Play Billing purchase flow (`BillingClient` setup, `SubscriptionTier`
  resolution from real purchases) is stubbed and needs wiring in
  `MainActivity.kt`.
