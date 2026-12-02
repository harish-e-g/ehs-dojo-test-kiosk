# EHS Dojo Test Kiosk

A touch-screen safety test for an EHS training centre. A trainee enters their name, answers a short shuffled set of questions, has a photo taken, and receives a personal certificate with a QR code.

**Live demo:** https://harish-e-g.github.io/ehs-dojo-test-kiosk/

## What it does

- 20 safety questions, shuffled for every attempt
- Name entry with an on-screen keyboard
- Instant score with a result level
- Photo from the device camera, with a file-upload fallback
- Certificate composed on screen, with a QR code carrying its details
- Settings for questions per round and the certificate text
- Works in landscape (kiosk) and portrait (phone)

## How to run

Open `index.html` in Chrome or Edge. Nothing to install, no server and no internet needed after the page loads. The camera needs the page to be opened over HTTPS (as on the live demo) or from a local file.

## Notes

- This public build is unbranded. Client-branded builds are not part of this repository.
- Demo only: results are kept in the browser on that device.

Built by [Prowesstics](https://prowesstics.com).
