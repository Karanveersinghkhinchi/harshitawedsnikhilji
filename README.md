# Harshita & Nikhil Ji  •  30–31 January 2027
## Local preview
Extract the entire ZIP first. Open dist/index.html in Chrome or Safari. For a server preview run `python -m http.server 8080 --directory dist` from this folder. Open http://localhost:8080 on that computer. All fonts, photos, animation frames, the Hindi folio, soundtrack and calendar are local. Only the Maps link needs the network.

## Music and opening
Tap the envelope once with media volume on. The invitation plays the complete supplied Chaap Tilak recording by Namita Choudhary. The music button mutes or restores playback. “Back to the cover” resets the playhead and keeps the chosen mute setting. The invitation is silent before the first tap.

The 3 minute 15 second recording plays from the beginning and repeats at the end. The original opening animation still runs for 4.54 seconds. Keep dist/music/chaap-tilak-namita.mp3 with dist/soundtrack.js. Reduced motion opens the cover immediately. Direct file playback may pause briefly when the song repeats.

## Hindi card
The 11 pages in the reader match dist/Harshita-Nikhil-Hindi-Card.pdf. The last page links to the location supplied in the PDF. Page 8, both schedules on the website, the countdown and calendar all use 11:50 PM IST on 31 January for Pheras. The other timings stay as supplied for each version. The Hindi card shows Kalash at 9 AM, Bhoj at 5 PM and Baraat at 6 PM. The online schedule and calendar show Kalash at 10:30 AM, Bhoj at 6 PM and Baraat at 5 PM.

## Album and artwork
All 17 original photographs are unchanged. The scratch pattern opens to an uncropped print. Swipe or use the previous and next buttons. Tap the print to open the larger viewer. Its arrow keys also work on desktop. The full album sizes each row by the actual image ratios. When swapping photos, update photoSize in dist/invitation.js and keep the row counts in album() equal to the photo total.

Sagai and Mayra have four square frames each, laid out two by two in dist/art/sagai.webp and dist/art/mayra.webp. Their stills are dist/art/3.webp and dist/art/5.webp. The other morning events keep their existing shared sheet. The Artwork folder contains larger WebP stills and standalone SVG vector traces. The SVGs have named fabric groups for the new dress colours. For the original painted texture use the WebP versions.

## Editing guide
- dist/index.html contains the English copy with Hindi alternatives in data-hi, all controls, and the welcome section. The family names and NH monogram come from the supplied invitation. The floral frame is scoped to the welcome page. The opening art is a new interpretation of the couple.
- dist/invitation.js contains the nine programme records in IST, address, guest salutation, countdown target, gallery, paper door transition and scratch interaction. Records sort by date and 24-hour time. Keep each id with its matching still, animation and calendar UID. Update the matching Hindi folio artwork if a printed time changes. If the wedding time changes, also update deadline, the cover and printed art. If dates move outside January 2027 also adapt the day formatter and calendar generator.
- dist/stage.js maps each programme to a grid and playback order. Sheet names, columns, zero-based frame IDs and duration per frame are defined in reels. The Carnival, Sagai, Mayra and Sangeet tracks have dedicated sheets. Keep the frames inside uniform square cells. The small scale overscan hides seams. Adjust anchors as a percentage of image dimensions when replacing an illustration. Each artwork has a full-size fallback still named 0.webp through 8.webp.
- dist/paper.css contains the paper, frame, font and responsive rules. Change --wine and --pine for brand colors. Keep the font licenses in dist/fonts when redistributing.
- To rebuild the nine start-only calendar entries after an edit, run `node calendar.cjs` in the extracted folder. The code converts explicit India offsets to UTC. No end times have been assumed. An import may open a calendar app, download a file or require a separate import depending on the phone. Replacing the web file cannot change previously imported calendar events.
- To replace the Google Maps search, set mapURL to the verified venue entrance link. The English spelling in the project is transliterated from the Hindi card.
- Guest-Links.html is a separate host utility. Open locally, paste your approved guest-facing URL, add the family name, choose a language and generate a link. Hindi example suffix `?lang=hi#guest=Mehta+Parivaar`. A URL fragment is not an access control. The tool never sends an invite or uploads a guest list.
- No address book, RSVP database, tracking or public telephone numbers are included. Confetti and light effects are local interactions.

## Delivery
Deploy only dist as a static directory after the client approves the audience, artwork, event order and photos. No build step, package install or API keys. This archive includes private photos and names. Keep it with the hosts and production team. A private preview does not give guests access.

## Review before distribution
Check the hotel entrance pin, English name spellings and guest-visible photos with the families. Illustrations are artistic interpretations. Family members and architecture do not establish the appearance of real guests or the venue. Mehndi is a decorative photo reveal only.
Test the final guest link in WhatsApp on iOS and Android, including low-data mode. Open without signing into the production account. Confirm both languages, calendar import at 11:50 PM IST on January 31, the exact map entry point, silent arrival, tap-to-play, full-song playback, mute, and the alternative tap reveal. No device-wide speed guarantees are implied.
