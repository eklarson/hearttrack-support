---
title: HeartTrack++ Features
permalink: /features
---

# HeartTrack++ Features

Short recordings from the iPhone app with a Polar H10. Each card on the main screen updates live while the strap is worn.

## Connecting

<video src="assets/connect.mp4" autoplay muted loop playsinline width="280" style="border-radius: 24px;" aria-label="HeartTrack++ opening: the title gains a plus as the strap connects and another when the heart rate goes live, then the ECG starts."></video>

A Polar H10 or Myzone connects on its own; any other standard Bluetooth heart-rate monitor is listed for you to tap. The title shows the connection: one plus when the strap connects, a second when the heart rate is live. Cards say what they are waiting for while the strap gets ready. The ECG and chest motion need a Polar H10.

## ECG and the average beat

<video src="assets/ecg.mp4" autoplay muted loop playsinline width="280" style="border-radius: 24px;" aria-label="The live ECG sweep from a Polar H10, then the average beat with its P, QRS, and T marks and PR, QRS, QT, and QTc."></video>

The Polar H10's single-lead chest ECG at 130 Hz, drawn as a 6-second sweep like a bedside monitor. Below it, the beats of the last minute are aligned and averaged into one clean beat, with PR, QRS, QT, and QTc measured from it. For looking at, not for diagnosis. A log's ECG can be shared as EDF+ or ISHNE.

## Breathing

<video src="assets/breathing.mp4" autoplay muted loop playsinline width="280" style="border-radius: 24px;" aria-label="The Breathing card: breathing rate from chest motion and from the heartbeat settle from rhythm unclear to clear and agree, over a live chest-motion wave."></video>

Breathing rate from two sources side by side: chest motion from the strap's accelerometer, and the heartbeat, which speeds up a little on each breath in. The card shows whether they agree, the live chest wave, and the rate over time. Breathing rate can be saved to Apple Health.

## Heart rate variability

<video src="assets/hrv.mp4" autoplay muted loop playsinline width="280" style="border-radius: 24px;" aria-label="The heart rate variability card: RMSSD, SDNN, the time-domain table, and the R-R histogram, then the live Poincaré plot with its SD1 and SD2 ellipse."></video>

RMSSD, SDNN, and the full time-domain table over 1, 2, or 5 minutes or the whole session, refreshed every beat. The R-R histogram and the Poincaré plot are drawn live, with dots coloured by age and the SD1/SD2 ellipse. The Statistics page explains every number. A daily check-in tracks your HRV against your own baseline.

## Logging and Apple Health

<video src="assets/logs.mp4" autoplay muted loop playsinline width="280" style="border-radius: 24px;" aria-label="The Logs page, then a log's details and its menu: Share Log, Save to Apple Health, Session statistics, Review recorded session, and Share for AI."></video>

Start logging at any time, keeping what the strap has already sent. Logs record every packet, beat, and ECG frame, and keep going overnight with the screen off. Save heart rate, HRV, breathing rate, and beat-to-beat times to Apple Health. Review a session afterwards, or use Share for AI to hand one summary file to the AI assistant of your choice.

## Session review

Open any log, even the one still recording, and drag the time slider through it. Every card follows: heart rate and RMSSD, breathing from both sources, the ECG strip and the average beat at that moment, HRV over the window you choose, and the Poincaré plot, on axes that can stay fixed for the whole session so the cloud's changes are easy to see.

<div style="display: flex; flex-wrap: wrap; gap: 24px;">
  <figure style="margin: 0; width: 230px;">
    <video src="assets/review.mp4" autoplay muted loop playsinline width="230" style="border-radius: 24px;" aria-label="Session statistics: dragging the time slider moves the selected moment on the heart rate and RMSSD chart, and the breathing rates and wave follow."></video>
    <figcaption>Heart rate, RMSSD, and breathing at any moment.</figcaption>
  </figure>
  <figure style="margin: 0; width: 230px;">
    <video src="assets/review-ecg.mp4" autoplay muted loop playsinline width="230" style="border-radius: 24px;" aria-label="Session statistics: the ECG strip and the average beat with PR, QRS, QT, and QTc change as the time slider moves."></video>
    <figcaption>The ECG and average beat at any moment.</figcaption>
  </figure>
  <figure style="margin: 0; width: 230px;">
    <video src="assets/poincare.mp4" autoplay muted loop playsinline width="230" style="border-radius: 24px;" aria-label="Session statistics: the Poincaré plot on fixed axes changes as the time slider moves through the session."></video>
    <figcaption>The Poincaré plot through the session, on fixed axes.</figcaption>
  </figure>
</div>

## Apple Watch and Apple TV

Record a run on Apple Watch with the same strap, then bring the log back to the iPhone. Show every live card on an Apple TV across the room.

---

[Home](./) · [Support](support) · [Privacy Policy](privacy)

© 2026 Erik Larson. All rights reserved.
