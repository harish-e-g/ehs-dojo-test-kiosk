# EHS Dojo Test Kiosk

A touch-screen Environment Validation test for an EHS training centre. A trainee enters their name, answers a short shuffled set of questions, has a photo taken, and receives a personal certificate with a QR code.

**Live demo:** https://harish-e-g.github.io/ehs-dojo-test-kiosk/

## What it does

- 15 environment validation questions, asked in a new order for every attempt
- Floating shapes on the home screen that animate on every PC, including Windows kiosks with animation effects turned off
- Name entry with an on-screen keyboard
- Instant score with a result level
- Photo from the device camera, with a file-upload fallback
- Certificate composed on screen, with a QR code carrying its details
- Settings for questions per test and the certificate text
- Works in landscape (kiosk) and portrait (phone)

## How to run

Open `index.html` in Chrome or Edge. Nothing to install, no server and no internet needed after the page loads. The camera needs the page to be opened over HTTPS (as on the live demo) or from a local file.

## Notes

- This public build is unbranded. Client-branded builds are not part of this repository.
- Demo only: results are kept in the browser on that device.

Built by Harish E G.

## Version 1.2.0
- Back button on the details screen, and a check-your-details screen before the test starts.
- Henry Ford portrait on the home screen; watercolour portrait in its own panel on every other screen, with rotating quotes from Henry Ford, Henry Ford II and Bill Ford.
- Answers in a 2 x 2 grid, darker text, and a "Powered by Prowesstics" footer badge.

## Version 1.2.1
- Uniform portrait panel on every screen after home.
- All quotes from Henry Ford's My Life and Work (1922): one per screen, and 15 different ones per test from a pool of 19.
- Certificate and confirm screens re-laid out.

## Version 1.3.0
- Pass mark 75% (12 of 15) for a certificate; "Almost there" screen below it.
- Repeated bin question replaced with an oil spill question.
- Renamed to Environment, CPTO, Ford India; footer removed.
- Bill Ford hero portrait on the first and last pages; Henry Ford secondary there.

## Version 1.3.1
- Smaller Bill Ford portrait; topic tiles on the home page; score by topic on the certificate page.

## Version 1.3.2
- QR code opens certificate.html (this site), where the certificate can be downloaded as PDF or image.
- 100% carbon-free electricity question, certificate issued by the Plant Environment Control Engineer, centred certificate layout, page bleed fixed.
- Renamed to Plant Environment - CPTO, Ford India.

## Version 1.3.3
- Certificate issuer line followed by CPTO Ford India.

## Version 1.3.4
- Redesigned level ribbon on the certificate.

## Version 1.3.5
- QR code and certificate download page removed; certificates are saved on the kiosk.
- Photo screen fits smaller kiosk screens; buttons aligned with their text; test-appropriate wording.
- Certificate of Environment Training, issued by Plant Environment Control Engineer, CPTO Ford India.

## Version 1.3.6
- New, larger Bill Ford portrait on the home page.
