# The Aether Ear

A nod to an era that never was. Or was it?

Imagine a single device where function, form and the romance of early wireless all lived together. The Aether Ear tips its hat to the radio sets of the early twentieth century, to the elegance of the Edwardian age, to Jules Verne with a wink and to Nikola Tesla with a smile, and above all to a lifelong love of radio.

It may look old, but it's about as modern as it gets. Every part was built for function and form, then lightly seasoned with whimsy. Keep your eyes open. Something stirs in the deep when the airship passes, the old warning on the map turns gold after dark, and a hidden switch waits for whoever finds it. Most balloons meet their end at the ruby, but now and then one slips away up the zero meridian.

*Vibe-coded with Claude.*

A wireless receiving apparatus for internet radio, built as if by a time traveller stranded in the Edwardian era: a mahogany cabinet, an ivory dial printed with long, medium and short waves, warm valves behind glass, a clockwork movement whose gears turn as you tune, and a parchment ticker tape that reports what the station is broadcasting.

Open the brass address hatch, paste any stream address, and press Transmit. The needle hunts across the band, locks on, and the set:

- pencils the station onto the short-wave dial and records it in your station log (a Google Sheet)
- rolls the country onto the drums behind the lens and points the terrestrial locator at it
- shows the date the station was logged
- reads the station's name, genre and current title where the stream's server publishes them, and ticks them along the tape
- moves the signal needle by how quickly the stream started and whether it stalls, and lets the temperature needle warm up as you climb the bands

Throw the brass half-moon switch to On to warm the set up; at Off the valves go dark and the sparks stop. Tap the Presets wheel to step to the next station in your log. To drop a station that has gone silent, press and hold it in the Receiving log (or right-click it) and choose Remove. Removals are kept on that device only, your Google Sheet is left as it is, and Restore removed stations brings them back. The Optics switch changes between the Pocket view for phones, the Cabinet view for tablets and desktops, and an E-ink view for e-paper readers (black and white, no glow, everything moves in a few still steps). The set picks one for you from the screen and remembers your choice.

## Built-in stations

The set ships with these free public stations, so it plays out of the box. It starts on The Kyoto Connection.

| Station | Country | Genre |
|---|---|---|
| The Kyoto Connection | Japan | Ambient, new age |
| Radio Swiss Classic | Switzerland | Classical |
| WFMT Chicago | United States | Classical, opera |
| Venice Classic Radio | Italy | Classical |
| Radio Swiss Jazz | Switzerland | Jazz |
| TSF Jazz | France | Jazz |
| Jazz24 | United States | Jazz, blues |
| JAZZ.FM91 | Canada | Jazz |
| AshiyaRadio | Japan | Jazz, bossa nova |
| Ella Swing & Big Band | Germany | Big band, swing |
| Old Time Radio | United States | 1930s to 1950s radio shows |
| Irie FM | Jamaica | Reggae |
| Radio Parsifal 91.9 | Italy | Italian pop and Top 40 |
| KCSN 88.5 Northridge | United States | College radio |
| WNYU 89.1 New York University | United States | College radio, new music |
| LAist 89.3 Pasadena | United States | Public radio, news and talk |
| KCRW 89.9 Santa Monica | United States | Public radio, music and talk |
| KSFS SF State | United States | College radio |
| KUOM Radio K Minnesota | United States | College radio, indie |
| KCSB 91.9 Santa Barbara | United States | College radio |
| KGOU 106.3 Oklahoma | United States | Public radio |
| WREK 91.1 Georgia Tech | United States | Student radio |
| WKCR 89.9 Columbia | United States | Student radio, jazz |
| WHRB 95.3 Harvard | United States | Student radio |
| WVBR 93.5 Cornell | United States | Student radio, rock |

Stations whose own terms say no to outside players are left out. Stations belong to their broadcasters. Streams can move or close; edit the `SEED` list in `index.html` to change them.

## Set it up (about five minutes, on a computer)

1. Make a new Google Sheet to be your station log.
2. In that sheet, open Extensions > Apps Script.
3. Replace the contents of `Code.gs` with this project's `Code.gs`.
4. Add an HTML file named `Index` and paste in this project's `index.html`.
   Optional: for the photographic look, add another HTML file named `Art` and paste in an art pack (see below).
5. Choose Deploy > New deployment > Web app. Set Execute as: Me, and Who has access: Only myself. Deploy, then allow the script to use your sheet when Google asks.
6. Open the web app link on your phone or tablet. On an iPhone, use Share > Add to Home Screen.

The script writes the column headings itself on first run: Name, Stream URL, Band, Dial kHz, Discovered, Notes, Country, Genre.

## Without Google

`index.html` also runs on its own: open it in a browser. Stations are then kept in that browser only, and Copy log rows copies them for pasting into a sheet.

## Good to know

- Streams must be `https://`. Browsers block `http://` audio on a secure page.
- On iPhone and iPad the volume knob sets the static only; use the side buttons for the station's volume.
- Country comes from the free [Radio Browser](https://www.radio-browser.info/) directory, or failing that from where the stream's server is (a guess). You can type or correct it in the sheet.
- Station details come from the stream server's public status pages (Icecast or Shoutcast). Many servers don't publish them, and then the tape shows what's in the log.
- The decorative city names on the dial are historical broadcasting towns. No real company, person or brand is named.


## The art pack

Everything in this repository is drawn in code and released under the MIT licence: the cabinet, dial, valves, gears and clockwork all work without any pictures.

The set can also wear an optional art pack: photographs of valves, brass gears, watch movements and mahogany. Our own art pack was made with Canva's AI image tool, so it isn't part of this repository or its licence. Canva's terms let its creator use those pictures, but whether others may reuse them freely is unsettled.

To use an art pack, put `art-pack.js` next to `index.html` (when opening the file directly), or add its contents to Apps Script as an HTML file named `Art` (wrapped in a `<script>` tag). It sets `window.AETHER_ART` to `{tube, bulb, gears: [two images], depth: [three images], wood}`, each a picture address. Leave any out and the set draws that part itself.

## Licence

MIT, © 2026 Cosmopolite. See `LICENSE`.
