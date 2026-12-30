<p align="center">
  <a href="https://sankicord.pages.dev/">
    <img src="https://sankicord.pages.dev/assets/og-banner.jpg" alt="SankiCord Official Android Voice & Audio Studio Engine by SANKI" width="100%" />
  </a>
</p>

<h1 align="center">SANKICORD — Official Android Voice &amp; Audio Engine (v3.0.0)</h1>

<p align="center">
  <strong>The Loudest Native ARM64 C++17 Mobile Voice &amp; 15-Stage Studio DSP Client — Created by SANKI</strong><br/>
  <em>Founder of Moggers Clan &amp; Vinland Clan</em>
</p>

<p align="center">
  <a href="https://sankicord.pages.dev/"><strong>Official Website</strong></a> •
  <a href="https://sankicord.pages.dev/what-is-sankicord"><strong>What is SankiCord?</strong></a> •
  <a href="https://sankicord.pages.dev/download"><strong>Download Free No-License v3.0.0 APK</strong></a> •
  <a href="https://sankicord.pages.dev/sanki"><strong>Creator SANKI &amp; Clans</strong></a> •
  <a href="https://discord.gg/n34NXPDehN"><strong>Official Discord</strong></a> •
  <a href="https://youtube.com/@radersontop?si=lzjN7GvFhjJbaCZX"><strong>YouTube (@radersontop)</strong></a>
</p>

---

## What is SankiCord?

**SankiCord** (also searched as **Sanki Cord** or **SankiCod**) is a custom, bare-metal **ARM64 C++17 Android voice and studio DSP client** created by **SANKI**. Built to unleash raw hardware audio and peak loudness on Android, SankiCord replaces bloated web wrappers with a 6.81 MB native engine (`libsindicate.so`):

- **Google Oboe 1.9.3 Raw Hardware ADC Bypass:** Opens `AAudio` Low-Latency in `InputPreset::Unprocessed` 48 kHz 32-bit Float mode with a 5-tier AAudio / OpenSL ES HAL recovery cascade.
- **Android Hardware Limiter Kill-Switch:** Explicitly disables Android's hardware `AutomaticGainControl` (AGC), `AcousticEchoCanceler` (AEC), and `NoiseSuppressor` (NS) directly on the active audio session.
- **510 kbps Pure Fullband CELT True Stereo (`libopus 1.5.2`):** Locks `OPUS_APPLICATION_RESTRICTED_LOWDELAY`, `OPUS_BANDWIDTH_FULLBAND`, `OPUS_SIGNAL_MUSIC`, 24-bit LSB depth, and `DTX=0` — completely bypassing 16-bit mono SILK voice fallback.
- **Unlocked Float32 Headroom:** Per-sample RMS ceiling + auto-retry prevents 3-byte Opus silence cutouts at extreme gain.
- **15-Stage Zero-Allocation Native C++17 DSP Studio Rack:** Pitchproof vocal shifter, Pitch-Locked Sub-Bass / Demon Octave synth, Psychoacoustic Ear-Slam, Stereo Noise Injection, 10-Band Equalizer APO (+ `.txt` import), 3-Band OTT Maximizer, Extreme Waveshaper / Bitcrusher, 5-Voice Stereo Wall Unison + Ring Mod, Saturation Knob, Wider 2.0, QuickHaas, Panipulator 3 + 3D Binaural Head Radar, Blackhole Diffusion Reverb, and 3-Stage Uncapped Output Gain (`+128 dB` Float32, `±32,676` Inner Gain, `±2.147B` Mega Gain).
- **DAVE MLS E2EE + Go Live H.264 Screen Share:** Native `libdave-jvm.so` voice/video encryption, zero-copy hardware H.264 MediaCodec screen sharing with Android 10+ internal audio capture, 8-second Instant VC Voice Parrot, and REC Media Soundpad.

---

## Free Public Download (No-License Edition v3.0.0)

- **Download Page & Install Guide:** https://sankicord.pages.dev/download
- **Direct Official APK (6.81 MB, ARM64 Android 8.0–15):** https://sankicord.pages.dev/downloads/SankiCord-PRO-NoKey-v3.0.0.apk
- **SHA-256:** `b19985622fb2a0badaf8b358bfb868536411c02d9657464e98ee35907fc8907f`

---

## Creator & Special Credits

- **Creator & Lead Architect:** **SANKI** — https://sankicord.pages.dev/sanki
- **Special Credits:** **MOGGERS CLAN** *(Founded by SANKI)* &amp; **VINLAND CLAN** *(Founded by SANKI)*
- **Official Discord Server (SANKICORD):** https://discord.gg/n34NXPDehN
- **YouTube:** https://youtube.com/@radersontop?si=lzjN7GvFhjJbaCZX
- **Instagram:** https://www.instagram.com/sankiisalwaysonfire/

---

*Disclaimer: SankiCord is an independent third-party audio engineering project by SANKI and is not affiliated with, endorsed by, or sponsored by Discord Inc.*