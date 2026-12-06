<a href="https://johanthegoat.xyz">
  <img width="100%" alt="Alphonso Braga, full-stack engineer. 111 projects, 67 running live, 18 backends, 9 languages. A mechanical drill worm bursts out of the ground, arcs over the name and burrows back down." src="./profile/driller.svg">
</a>

<p align="center">
  <b>Full-stack engineer.</b> I write the interface, the service behind it and the schema under that,
  <br>in whichever language the problem actually wants.
</p>

<p align="center">
  Open for paid freelance, contract and full-time work:
  <a href="https://johanthegoat.xyz/hire/">hire me</a> ·
  <a href="https://johanthegoat.xyz/security/">cybersecurity and web security</a> ·
  <a href="https://johanthegoat.xyz/blog/">security guides</a>
</p>

<p align="center">
  <a href="https://johanthegoat.xyz"><img alt="Portfolio" src="https://img.shields.io/badge/johanthegoat.xyz-5b9dff?style=flat-square&labelColor=08090a&logo=vercel&logoColor=white"></a>
  <a href="https://johanthegoat.xyz"><img alt="Projects" src="https://img.shields.io/badge/111%20projects-a2a8b0?style=flat-square&labelColor=08090a&logo=github&logoColor=white"></a>
  <a href="https://johanthegoat.xyz"><img alt="Live" src="https://img.shields.io/badge/67%20running%20live-a2a8b0?style=flat-square&labelColor=08090a&logo=googlechrome&logoColor=white"></a>
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=johanthegoatt&base=2582&label=Profile%20views&color=1f78d1&style=flat">
</p>

---

### What I build

Projects that run, not screenshots of projects. Fifty-three of them run in a browser tab and have to
hold their frame rate while they do it, driving hand and face tracking through WebGL particles or
compute shaders written in WGSL. The rest carry a real backend: schemas, migrations, HTTP APIs, a
CRDT that reconverges three offline replicas without a server deciding anything. Some are desktop
builds, some ship to Android, and one point of sale runs on a restaurant counter.

Every project states the problem, the approach and a measured result. The whole catalog builds from
one source tree into a single deployment and routes by hostname, so a case study can never link to a
stale copy of its own app.

---

### Selected work

| Project | What it is | Stack |
| :-- | :-- | :-- |
| **[Rangewell](https://github.com/johanthegoatt/rangewell)** | Does a version fit a version range? Put in a version and a range like `^1.2.3` and it says whether it fits, then reads the range back in plain words as a floor and a ceiling. It expands the caret, tilde, wildcard and hyphen shorthands, compares by the semver precedence rules, keeps the rule that a prerelease like `2.0.0-rc.1` does not satisfy `^2.0.0` on its own, and when a version misses says which way. The same check a package manager runs, in the browser with the network blocked. Caret helps. | JavaScript |
| **[Crumbwell](https://github.com/johanthegoatt/crumbwell)** | Reads a `Set-Cookie` header back in plain words. Paste one line or a whole response's worth and it lays each cookie out field by field, works out the real expiry (`Max-Age` over `Expires`, neither means a session cookie), and flags the settings that bite: `SameSite=None` or `Partitioned` with no `Secure`, no `HttpOnly` on a cookie a script could read, and a broken `__Host-`/`__Secure-` prefix. Rules from RFC 6265 and the cookie-prefixes draft; the page blocks every network connection. Crumb helps. | JavaScript |
| **[Claimwell](https://github.com/johanthegoatt/claimwell)** | Reads a JSON Web Token back in plain words. It splits the token on its dots, decodes the header and payload, labels the seven RFC 7519 claims, turns `exp`, `nbf` and `iat` into dates, and says whether it is in date, expired or not valid yet. It flags `alg: none` and the rest, checks an HS256 signature against a secret you paste with the browser's own crypto, spots an encrypted JWE, and blocks every network connection so a pasted token cannot leave the page. Dot helps. | JavaScript, Web Crypto |
| **[Cronwell](https://github.com/johanthegoatt/cronwell)** | Reads a cron line back in plain words and shows when it runs next. Paste `0 9 * * 1-5` and it says "At 9:00 AM, Monday to Friday", lists the next few run times, and flags which of the five fields is wrong as you type. Handles ranges, lists, steps, names and the `@hourly`…`@yearly` shortcuts, and gets the day-of-month / weekday rule right — both set means either one, the way the original cron does. Run times are worked out in UTC, strictly after now. Tock the clock helps. | JavaScript |
| **[Shelfwell](https://github.com/johanthegoatt/shelfwell)** | Will the shelf sag? Put in its size, what it's made of and what goes on it, and it works out how many brackets it needs and how far it would dip in the middle, from the loaded-beam deflection formula — the dip rises with the span to the fourth power and falls with the shelf's thickness cubed, so a thicker board beats a deeper one. It draws the shelf sagging between its brackets to scale and flags the fixings. Brack the bracket helps. | JavaScript, SVG |
| **[Studwell](https://github.com/johanthegoatt/studwell)** | What to buy to frame and board an internal stud partition wall. Put in the length and height and it works out the studs at 400 or 600 mm centres, the head and sole plates and the noggins, the plasterboard for both faces, the insulation and the screws, allows for a door opening with its header, and draws the frame to scale. Figures to the British Gypsum White Book and NHBC dry-lining. Noggin the timber offcut helps. | JavaScript, SVG |
| **[Floorwell](https://github.com/johanthegoatt/floorwell)** | How much laminate or click-vinyl flooring to buy and how it sets out. Put in the room, your plank and the pack coverage, and it gives the packs with waste by pattern, the rows, and the fix for a thin last row — rip the first row to match so both edges are even — plus the underlay, the beading, and the gap, stagger and settle a floating floor needs (Quick-Step / Pergo / BS 8203). Finn the floorboard helps. | JavaScript, SVG |
| **[Loftwell](https://github.com/johanthegoatt/loftwell)** | How much loft insulation to buy to reach the recommended 270 mm, how to lay it, and how much it cuts the heat lost through the roof. Put in the loft size and what's already up there and it finds the top-up, splits it into the layer between the joists and the layer over them, counts the rolls, and works out the U-value before and after against the 0.16 Part L benchmark. Drawn to scale, to the Energy Saving Trust guidance. Woolly the loft roll helps. | JavaScript, SVG |
| **[Spoutwell](https://github.com/johanthegoatt/spoutwell)** | What gutter and how many downpipes a roof needs to carry its rain away without spilling over the wall. Put in the roof size and pitch and it finds the effective catchment, the flow at 75 mm/hr, the smallest half-round gutter that carries it, and the downpipes — splitting a big roof across outlets and showing how a centre outlet drains twice the roof. Drawn to scale, to Approved Document H / BS EN 12056-3. Drip the raindrop helps. | JavaScript, SVG |
| **[Radwell](https://github.com/johanthegoatt/radwell)** | What size radiator does a room need? Put in the room and it gives the heat needed in watts and BTU, then the radiator to buy once your boiler or heat pump runs the water cooler than the box assumes — output falls with the water-to-room gap by the EN 442 radiator exponent, so on a heat pump you often need roughly double the rated size. Rad the radiator helps. | JavaScript, SVG |
| **[Risewell](https://github.com/johanthegoatt/risewell)** | Plan a flight of steps. Put in the floor-to-floor height and it splits the climb into equal steps (every step the same height is the rule people miss), works out the tread depth and the pitch, draws the flight to scale, and ticks the result against the stair rules — UK Building Regs Part K or the US IRC. Newel the post helps. | JavaScript, SVG |
| **[Hangwell](https://github.com/johanthegoatt/hangwell)** | Where to put the nail. Put in your frame sizes and the wall, and it works out the exact nail height off the floor, spaces a row of frames evenly by lining them up on their centre lines, flags a wide or heavy frame for two hooks, and says what fixing the wall needs for the weight. It draws the wall to scale with every nail marked. Tack the thumbtack helps. | JavaScript, SVG |
| **[Picket](https://github.com/johanthegoatt/picket)** | What to buy for a fence. Tell it how long a run you want and it gives the shopping list: how many panels and posts, how long the posts need to be, the bags of postmix to set them in, and the gravel boards and caps. It counts one more post than panels, sizes the post from a buried third of its height, and shows the cut on the last panel. Perry the post helps. | JavaScript, SVG |
| **[Deckwell](https://github.com/johanthegoatt/deckwell)** | What to buy and how to lay a timber deck. Put in the deck size and your board and it gives the boards with spares, the joists and their spacing, the screws, and the gaps that keep a deck from rotting — 400 mm joist centres for a square lay, 300 mm for a diagonal, a 5–8 mm board gap, cross-ventilation underneath. It draws the deck to scale, to the TDCA builder's guidance. Dex the deck board helps. | JavaScript, SVG |
| **[Ampton](https://ampton.johanthegoat.xyz)** | Is that too much on one socket? Add up everything plugged into one wall socket or extension lead and see if it's within the 13-amp (about 3,000-watt) limit or heading for an overload. It catches the four-way trap (a lead is rated for the whole lead, not per socket), flags the high-power appliances best left on their own socket, and warns about daisy-chaining. Jack the plug helps. | JavaScript, SVG |
| **[Trivet](https://trivet.johanthegoat.xyz)** | Work out what time to put the roast in so dinner lands on the table on time and cooked through. Tell it what you're cooking, the weight and when you want to eat, and it counts back to the oven time, the time it comes out, the temperature to cook to, and when to start thawing a frozen bird. Pip the thermometer helps. | JavaScript, SVG |
| **[Dropmatch](https://dropmatch.johanthegoat.xyz)** | Work out how many rolls of wallpaper a room really needs. A patterned paper needs more than "width times height" says, because every strip has to line up and the offcut is waste. Dropmatch gives the drops, the rolls, the waste and a spare, and shows how a straight match and a half-drop differ. Sweep the smoothing brush helps. | JavaScript, SVG |
| **[Parcelwise](https://parcelwise.johanthegoat.xyz)** | Work out what a courier will really charge to post a parcel. They bill on the greater of the weight and the box size, so a light thing in a big box costs a fortune. Parcelwise shows the volumetric weight, which one you'll be billed on, how much air you're paying for, and the smaller box that would stop it. Boxy the box helps. | JavaScript, SVG |
| **[Draper](https://draper.johanthegoat.xyz)** | Work out how much fabric to make your curtains: the metres to order, the number of widths to join, the cut length and the waste, from the track width, drop and heading style. A curtain is gathered, so it needs far more fabric than the window is wide. Bobbin the spool helps. | JavaScript, SVG |
| **[Layline](https://layline.johanthegoat.xyz)** | Work out how much carpet or vinyl to buy off a fixed-width roll, which way to run it, where any seam falls and how much you waste. It tries both ways round and prefers the one that needs no seam. Rollo the roll helps. | JavaScript, SVG |
| **[Sizely](https://sizely.johanthegoat.xyz)** | Turn a US, UK or EU size into the others, or get your size from a measurement, for shoes and clothes. It leans on the measurement because fit, not price, is the top reason clothes get sent back. Tam the tape measure helps. | JavaScript, SVG |
| **[Packfit](https://packfit.johanthegoat.xyz)** | Will your bag fit? Type its size and weight, pick the airline, and get a plain yes or no with the exact amount to shave off or lift out. Measures a cabin bag side by side and a hold bag on the three sides added up. Stow the suitcase helps. | JavaScript, SVG |
| **[Readyby](https://readyby.johanthegoat.xyz)** | Tell it what you're cooking and when you want to eat, and it works out when to start each dish so the roast, the potatoes and the veg all land together, with safe pull temperatures and an oven-clash check. Ding the kitchen timer helps. | JavaScript, SVG |
| **[Divvy](https://divvy.johanthegoat.xyz)** | Split the rent when the rooms aren't equal. Everyone says what each room is worth to them and it sets envy-free rents nobody would swap, with shared bills on top. Nook the little house helps. | JavaScript, SVG |
| **[Recoup](https://recoup.johanthegoat.xyz)** | Track the last day you can take things back. It counts down every return window, sorts by what closes first, and knows the rights the law gives you on top of the shop's policy. Fetch the dog keeps watch. | JavaScript, SVG |
| **[Fridgewise](https://fridgewise.johanthegoat.xyz)** | Keep a quick list of what's in your fridge, freezer and cupboard and it sorts itself by what to eat first, using published food storage times so less gets thrown away. Frost the fridge keeps watch. | JavaScript, SVG |
| **[Wattson](https://wattson.johanthegoat.xyz)** | Add the things in your home and see what each one costs to run for a year, with the standby you forget about counted and the daily standing charge kept separate. Watt the meter helps. | JavaScript, SVG |
| **[Prorate](https://prorate.johanthegoat.xyz)** | Work out a mid-month move's rent three ways at once, see the gap between the methods, and add up the full cheque for day one. Kee the key helps. | JavaScript, SVG |
| **[GoodHours](https://johanthegoat.xyz/work/goodhours/)** | Add where everyone is and when they work, and see the meeting times inside everyone's day, with clock change warnings and fair turn-taking when nobody's day lines up. Sol the sun helps. | JavaScript, Intl API, SVG |
| **[RoomCoat](https://johanthegoat.xyz/work/roomcoat/)** | Measure a room and see how much paint it needs and the cheapest tins to buy, with doors, windows, ceilings and new plaster counted. Dab the paint tin helps. | JavaScript, SVG |
| **[Batchwise](https://johanthegoat.xyz/work/batchwise/)** | Make any recipe bigger, smaller or fit your pan. Writes amounts in the cups and spoons you own, or grams from a real weight chart, and handles part of an egg. Scoop the measuring cup helps. | JavaScript, SVG |
| **[ChoreShare](https://johanthegoat.xyz/work/choreshare/)** | A fair chore rota for a shared house or family. Splits jobs by time, not count, rotates the worst ones and writes the group chat message. Suds the soap bubble helps. | JavaScript, SVG |
| **[FocusForge](https://johanthegoat.xyz/work/focusforge/)** | A focus timer that keeps time in a hidden or reloaded tab, rings when time is up and shows where your week went, with Ember the spark mascot. | JavaScript, Web Audio, SVG |
| **[Shelf Check](https://johanthegoat.xyz/work/shelf-check/)** | Type what each shelf label says and see which pack is really cheaper, with multi-buy offers counted and the bigger-pack trap flagged. Works offline in the shop. | JavaScript, PWA |
| **[EvenUp](https://johanthegoat.xyz/work/evenup/)** | Split group costs and settle up in the fewest payments, solved exactly with a subset dynamic program. Writes the pay-me-back message for you. | JavaScript, SVG |
| **[Setout](https://setout.johanthegoat.xyz)** | How many tiles a floor or wall needs, with spares, and where to start laying them so you don't finish on a thin sliver cut. Set-out follows BS 5385 and the TCNA wastage bands. | JavaScript, SVG |
| **[MindMesh Board](https://johanthegoat.xyz/work/mindmesh/)** | Jot ideas, link them, and tidy them with a force-directed layout. Keyboard first, a pasted list becomes a map, and deletes stay deleted across tabs. | JavaScript, SVG, BroadcastChannel |
| **[Rate Limit Lab](https://johanthegoat.xyz/work/ratelimit-lab/)** | Five rate limiting algorithms, an HTTP middleware that speaks the IETF RateLimit headers, and a simulator that runs them side by side. | JavaScript, Node |
| **[Idempotency Lab](https://github.com/johanthegoatt/idempotency-lab)** | An Idempotency-Key middleware for node:http built to the IETF draft, and a simulator that shows what retries do to a payments API with and without it. | JavaScript, Node |
| **[Lux](https://johanthegoat.xyz/work/lux/)** | A business operating system. A business signs up, picks its type, and gets a public site, a customer record, a booking or order flow and numbers that all know about each other. | Next.js, TypeScript, PostgreSQL |
| **[Kivo](https://johanthegoat.xyz/work/kivo/)** | A life operating system: one account holding Money, School, Commute, Life and Local, with a home brief that reads all five together to say what the day asks of you. | Next.js, TypeScript, PostgreSQL |
| **[Aegis Scan](https://johanthegoat.xyz/work/aegis-scan/)** | Defensive web-security assessment. Passive scans of headers, cookies, TLS, DNS and technology hints, graded A to F with a remediation report. | Next.js, Drizzle, PostgreSQL |
| **[ONNX Digit Lab](https://johanthegoat.xyz/work/onnx-digit-lab/)** | A 26 KB neural network classifying on device. The runtime walks WebGPU, then WebGL, then WASM, and reports where it landed instead of guessing. | ONNX Runtime Web, WebGL, WASM |
| **[WebGPU Vision Lab](https://johanthegoat.xyz/work/webgpu-vision-lab/)** | Four filters written twice, once as a Canvas2D loop and once as a WGSL compute shader, on the same webcam frame. Measured 22.8x on blur, 2.1x on Sobel. | WebGPU, WGSL, WebRTC |
| **[SAT0RU](https://johanthegoat.xyz/work/sat0ru/)** | Hand-tracked technique visualiser. A classifier reads 21-point landmarks per frame and votes across a rolling window, with a geometric fallback when confidence drops. | Three.js, MediaPipe, TensorFlow.js |
| **[Local-First Sync](https://johanthegoat.xyz/work/local-first-sync/)** | A last-writer-wins CRDT with vector clocks and causal delivery, written from scratch. Property-tested across 40 randomised edit-and-gossip orders. | JavaScript, CRDT, Node |
| **[UPCAT Reviewer](https://johanthegoat.xyz/work/upcat-reviewer/)** | Adaptive study system over 1,017 questions and 28 topics that learns which topics you are weak at and schedules what to review next. | PWA, IndexedDB, Service Worker |

<p align="right"><a href="https://johanthegoat.xyz"><b>All 99 projects</b></a></p>

---

### Latest updates

<!-- updates:start -->
**6 December 2026**: a new semver range tester, plus the JWT reader, the cookie inspector, the security scanner and the cron translator each sharpened, every change backed by a standard and shipped with tests.

- **New: [Rangewell](https://github.com/johanthegoatt/rangewell)** answers the question every dependency raises: does this version fit this range? Put in a version and a range like `^1.2.3` and it says whether the version fits, then reads the range back in plain words (a caret, a tilde, a wildcard and a hyphen range all expand to a floor and a ceiling it shows you). It keeps the rule that catches everyone, that a prerelease like `2.0.0-rc.1` does not satisfy `^2.0.0` on its own, and when a version misses it says which way: below the floor or past the ceiling. The whole engine (parse, compare by the semver precedence rules, expand a range, test satisfy) runs in the browser with the network blocked, and the precedence chain is checked against the spec's own example in the tests. Caret the little `^` helps.
- **[Claimwell](https://github.com/johanthegoatt/claimwell)**: it now flags where a verifier is told to find its key, `jku`/`x5u` (a URL to fetch it from) and `jwk`/`x5c` (the token carrying its own key, which a server must never trust), both standard JWT attack surface (RFC 7515, OWASP); it flags timestamps that don't add up (`exp` at or before `iat`, `nbf` at or after `exp`, an `iat` in the future); and it warns when a token is too big for one cookie (about 4 KB) or a request header (about 8 KB), where it would be dropped or rejected before the app ever reads it.
- **[Crumbwell](https://github.com/johanthegoatt/crumbwell)**: it now checks the characters in the cookie name and value against the rules in RFC 6265 section 4.1.1, since a browser quietly drops a cookie whose name has an illegal character and can cut a value off at a bad one, so a line that looks fine never sets the cookie.
- **[Aegis Scan](https://github.com/johanthegoatt/aegis-scan)**: two more passive checks, a missing `Cross-Origin-Opener-Policy` (which keeps a page opened from another site cut off from its opener), and a `Content-Security-Policy` that controls scripts but leaves out `base-uri` or `object-src`, both of which can be used to slip past it.
- **[Cronwell](https://github.com/johanthegoatt/cronwell)**: it now recognises `@reboot`, the one shortcut that isn't a clock schedule, and says it runs once when cron or the daemon starts rather than guessing times for it.

**5 December 2026**: a new cookie inspector, plus the JWT reader, the cron translator, the security scanner and the gutter planner each sharpened, every change backed by a standard and shipped with tests.

- **New: [Crumbwell](https://github.com/johanthegoatt/crumbwell)** reads a `Set-Cookie` header back in plain words. Paste one line or a whole response's worth, one per line, and it lays each cookie out field by field, works out the real expiry (`Max-Age` wins over `Expires`, neither means a session cookie), and flags the settings that bite: `SameSite=None` or `Partitioned` with no `Secure` (the browser drops the cookie), a cookie with no `HttpOnly` that a script could read, and a `__Host-`/`__Secure-` name whose rules aren't met. The rules follow RFC 6265, the cookie-prefixes draft and what the browsers actually do, and the page blocks every network connection so a pasted cookie cannot leave it. Crumb the biscuit helps.
- **[Claimwell](https://github.com/johanthegoatt/claimwell)**: it now labels the common non-registered claims too, the OpenID Connect ID-token and profile claims and the OAuth access-token claims (`azp`, `nonce`, `auth_time`, `scope`, `email`, `name`…), and calls out a `typ: at+jwt` header as an access token (OpenID Connect Core, RFC 9068), so an ID token or an access token reads without a spec open beside you.
- **[Cronwell](https://github.com/johanthegoatt/cronwell)**: it now understands the Quartz day specifiers people reach for — `L` for the last day of the month, `d#n` for the nth weekday (`5#3` is the third Friday), `dL` for the last such weekday, and `?` for "no specific value" — read back in plain words and worked through across month boundaries.
- **[Aegis Scan](https://github.com/johanthegoatt/aegis-scan)**: three more passive checks — a `SameSite=None` cookie set without `Secure` (which browsers silently drop, so the feature quietly breaks), a missing `Permissions-Policy`, and a `Content-Security-Policy` that still allows `unsafe-inline` or `unsafe-eval`. The scanner is now its own public repo.
- **[Spoutwell](https://github.com/johanthegoatt/spoutwell)**: the gutter fall. It now works out how far to tip the gutter towards its outlet for your run, about 1:600 to 1:350 as a drop in millimetres (half the run each way for a centre outlet), the figure the level-gutter capacity table leaves out.

**4 December 2026**: a new token inspector and five tools sharpened, each change backed by a standard or a real rule and shipped with tests.

- **New: [Claimwell](https://github.com/johanthegoatt/claimwell)** reads a JSON Web Token back in plain words. Paste a token and it splits it on its dots, decodes the header and payload, labels the seven registered claims from RFC 7519, turns `exp`, `nbf` and `iat` into dates with a rough "in 3 days", and says whether it is in date, expired or not valid yet. It flags the things that bite, `alg: none` first, checks an HS256 signature against a secret you paste with the browser's own crypto, and spots an encrypted JWE rather than choking on it. The page is served with a policy that blocks every network connection, so a pasted token or secret cannot leave it. Dot helps.
- **[Cronwell](https://github.com/johanthegoatt/cronwell)**: two additions. It now reads the six-field cron form with a seconds field in front, the one Quartz, Spring and node-cron use, down to the second; and it can show the next run times in your own time zone as well as UTC, with a note that cron itself runs in the server's zone, not yours.
- **[Treadwell](https://github.com/johanthegoatt/treadwell)**: the handrail and guarding. It now works out which sides need a handrail (both when the flight is wider than a metre), the handrail and balustrade heights, and how many balusters fill the raked length so that no 100 mm sphere can pass between them, the rule that stops a small child slipping through (Approved Document K).
- **[Shelfwell](https://github.com/johanthegoatt/shelfwell)**: the shelf's own weight. A board sags under its own mass before anything is put on it, so the sag now adds the self-weight from the material's density, which matters most for a dense or thick board over a long span, the way a sagulator counts the dead load.
- **[Brickwell](https://github.com/johanthegoatt/brickwell)**: the footing. It now sizes the concrete strip the wall stands on, at least twice the wall thickness and never under 300 mm wide, with the volume and the bags of ready-mix, and flags a footing that projects further each side than it is deep, which plain concrete cannot carry (Approved Document A).
- **[Pleatwell](https://github.com/johanthegoatt/pleatwell)**: what hangs the curtain. Alongside the fabric it now lists the heading tape and the hooks (about one every 8 cm of the finished width), or the eyelet rings or the tabs for those headings, the parts the cloth sum leaves out (Rufflette / John Lewis heading-tape guidance).

**3 December 2026**: a new cron tool and six tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Cronwell](https://github.com/johanthegoatt/cronwell)** reads a cron line back in plain words and shows when it runs next. Paste a line like `0 9 * * 1-5` and it says "At 9:00 AM, Monday to Friday", lists the next few run times with a rough "in 3 hours" beside each, and points out which of the five fields is wrong as you type. It handles ranges, lists, steps, month and weekday names and the `@hourly`…`@yearly` shortcuts, and gets right the rule people forget — when both the day of the month and the weekday are set, the job runs on either one, not both, the way the original cron does. The run times are worked out in UTC so the answer is the same on every machine. Tock the clock helps.
- **[Radwell](https://github.com/johanthegoatt/radwell)**: two additions. A radiator sized only to hold a room warm can't also warm it up from cold, so on an on-and-off heating pattern it now adds the BS EN 12831 reheat allowance; and for a bathroom it sizes up a heated towel rail, since towels draped over it block about a sixth of its heat.
- **[Loftwell](https://github.com/johanthegoatt/loftwell)**: two additions. It now sets out the eaves ventilation an insulated loft needs — a 50 mm air gap held clear with rafter trays and a continuous 10 mm vent (25 mm on a shallow roof) — so the wool can't block the airflow and let the roof go damp (BS 5250 / NHBC); and the tank-and-pipe lagging a now-colder loft needs, leaving the wool off from under the cold tank so some house heat keeps it above freezing (Energy Saving Trust).
- **[Spoutwell](https://github.com/johanthegoatt/spoutwell)**: where the water drains. If the downpipe can't reach a sewer it goes to a soakaway, so it now works out a first-pass storage volume from the roof area, the pit or crate size, and the rule that catches people — a soakaway must sit at least 5 m from the house so it can't soften the ground under the footings (Approved Document H3 / BRE Digest 365).
- **[Studwell](https://github.com/johanthegoatt/studwell)**: where it meets other walls. A plain end stud gives the joining wall's board nothing to screw to, so it now adds the junction studs people miss — one at an internal corner, a pair at a T-junction — and carries them into the timber and the fixings (British Gypsum White Book).
- **[Deckwell](https://github.com/johanthegoatt/deckwell)**: fixing it to the house. A deck against the house usually hangs off a ledger board instead of a beam and posts, so it now works out the coach screws into the wall and a joist hanger per joist, and the detail that rots a wall when it's skipped — hold the ledger off the wall to drain and keep the deck surface 150 mm below the damp-proof course (TDCA).
- **[Lawnwell](https://github.com/johanthegoatt/lawnwell)**: the one-third rule. Scalping a lawn — taking off more than a third of the blade at once — shocks it and lets moss and weeds in, so from the height it's at now and the height you want it now spaces the cut over several mows, never more than a third at a time (RHS lawn care).

**2 December 2026**: a new shelf planner and seven building tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Shelfwell](https://github.com/johanthegoatt/shelfwell)** answers the question everyone asks before they put a shelf up: will it sag? Put in the shelf's size, what it's made of and what goes on it, and it works out how many brackets it needs and how far the middle would dip, from the standard loaded-beam deflection formula (the same one a woodworker's sagulator uses). The dip climbs with the span to the fourth power and the weight, and falls with the material's stiffness and the shelf's thickness cubed, so a thicker board stiffens it far more than a wider one. It draws the shelf sagging between its brackets against a flat line and flags the fixings for a stud or masonry wall. Brack the bracket helps.
- **[Loftwell](https://github.com/johanthegoatt/loftwell)**: boarding the loft for storage. Laying boards straight onto the joists squashes the wool down to the joist depth and crushed wool stops insulating, so it now works out the raised loft legs to lift the boards clear of the full 270 mm, and shows the heat penalty of boarding flat — the U-value it throws away (Energy Saving Trust / NIA).
- **[Deckwell](https://github.com/johanthegoatt/deckwell)**: a picture-frame border. A board run round the edge with the field boards butted into it needs extra framing, because the field-board ends and the border's inner edge can't both sit on one beam, so it adds the border boards and the inner trimmer line right round (TDCA detail).
- **[Subbase](https://github.com/johanthegoatt/subbase)**: edge restraint. The detail people skip and then watch the drive creep: it now works out the perimeter edgings and the concrete to bed and haunch them, dropping any side that runs against a wall (Pavingexpert guidance).
- **[Picket](https://github.com/johanthegoatt/picket)**: a gate in the run. A gate is more than a gap — the hinge post carries the swing, so it's set deeper and in more concrete, and it now gives the two gateposts, the hinges (three for a wide gate), the latch and drop bolt, and the rule that trips everyone up: run the brace up from the hinge side or the gate sags.
- **[Brickwell](https://github.com/johanthegoatt/brickwell)**: weep holes and the base DPC. A cavity wall needs a damp-proof course along the base and open perp joints just above it to drain the cavity, so it now counts the weep holes at 450 mm centres and the DPC length per leaf (NHBC / Approved Document C).
- **[Floorwell](https://github.com/johanthegoatt/floorwell)**: over underfloor heating. The floor and its underlay insulate the heat from the room, so it now adds their togs and checks them against the 2.5 limit (1.5 for the best output), warning when a thick underlay would throttle the heat and noting the 27 °C surface cap (EN 1264).
- **[Spoutwell](https://github.com/johanthegoatt/spoutwell)**: room to expand. Plastic gutter grows and shrinks a lot with the weather, so it now works out the total movement over the run and the gap to leave the gutter short of each union's stop, and the rule to sit it loose in the brackets so it can slide (FloPlast / Marley).

**1 December 2026**: a new partition-wall planner and six building tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Studwell](https://github.com/johanthegoatt/studwell)** works out what to buy to frame and board an internal stud partition wall. Put in the length and height and it counts the studs (one at each end, the rest at 400 or 600 mm centres), the head and sole plates and the noggins, the plasterboard for both faces, the insulation to fill the gap and the screws, allows for a door opening with its header and trimmer studs, and draws the frame to scale. The spacing and board rules follow the British Gypsum White Book; the 300 mm screw spacing is the NHBC dry-lining figure. Noggin the timber offcut helps.
- **[Floorwell](https://github.com/johanthegoatt/floorwell)**: two additions. It now fits expansion joints when a floating floor runs past about 12 m (and always under a doorway), since one unbroken sheet moves more than the edge gap can take; and it flags the damp-proof membrane a concrete or screed subfloor needs under the floor, sized with the laps and the upstand (Quick-Step / NWFA / BS 8203).
- **[Brickwell](https://github.com/johanthegoatt/brickwell)**: two additions. It works out the vertical movement joints a long wall needs — clay brick expands so joints go about every 12 m, concrete block shrinks so every 6 m — and, for a cavity wall, the wall ties to pin the two leaves at about 2.5 per square metre with extras up the opening reveals (NHBC Standards 6.1 / PD 6697).
- **[Deckwell](https://github.com/johanthegoatt/deckwell)**: the joist span check. Pick a joist size and it checks whether it carries the deck's width between the frame beams, and if not it adds the intermediate bearers to bring each supported span back under the limit (indicative C16 figures to the TDCA Table 4).
- **[Radwell](https://github.com/johanthegoatt/radwell)**: splitting the heat. A big room warms more evenly with two radiators than one long one, so it now divides the rated output across the number you want and gives the size of each, to sit under the windows.
- **[Spoutwell](https://github.com/johanthegoatt/spoutwell)**: the parts list. Alongside the gutter and downpipe sizing it now lists the gutter lengths, the union clips, the fascia brackets at about 1 m centres, the stop-ends and running outlets, and the downpipe clips, bends and shoe (FloPlast / Marley fitting instructions).
- **[Risewell](https://github.com/johanthegoatt/risewell)**: headroom and the stairwell opening. It works out how long the hole in the floor above has to run to keep 2000 mm clear headroom up the pitch line (2032 mm under the IRC), from the floor depth and the pitch — the measurement people miss when they cut a new stairwell.

**30 November 2026**: one new project and six household tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Loftwell](https://github.com/johanthegoatt/loftwell)** works out how much loft insulation to buy to reach the recommended depth, how to lay it, and how much it cuts the heat lost through the roof. Put in the loft size and what's already up there, and it finds the top-up to 270 mm, splits it into the layer that fills between the joists and the layer that goes over them at right angles to cover the timber, and counts the rolls. It works out the U-value before and after from the depth and the wool's conductivity, and the drop in roof heat loss against the 0.16 Part L benchmark, and draws a section through the loft floor to scale. The 270 mm depth and the two-layer method follow the Energy Saving Trust and the National Insulation Association. Woolly the loft roll helps.
- **[Lawnwell](https://github.com/johanthegoatt/lawnwell)**: the right time of year. Pick the month and it says whether it is a good time to sow or turf, since grass seed only germinates once the soil is about 8 to 10 degrees and moist, so the RHS points at mid-spring and early autumn and warns off a dry summer and a cold winter. Turf is more forgiving but still roots in best in spring and autumn.
- **[Hangwell](https://github.com/johanthegoatt/hangwell)**: mounting a TV. A TV is watched sitting down, so its middle wants to sit at seated eye level, lower than a picture. It works the floor heights from the screen diagonal (the real panel height for the aspect ratio), and if the bottom has to clear a mantel it raises the mount and gives the downward tilt angle.
- **[Dropmatch](https://github.com/johanthegoatt/dropmatch)**: lining the wall first. It now counts the plain lining paper to cross-line the wall before a delicate or dark paper, from the wall size and the standard 10 m by 560 mm lining roll, so the forgotten buy is on the list.
- **[Barrow](https://github.com/johanthegoatt/barrow)**: next year's top-up. An organic mulch rots down into the soil, so it now works out roughly how much to buy next year to bring the bed back up to depth, about an inch a year for coarse bark and more for a fine compost (UF/IFAS, Illinois Extension). Gravel and sand do not, so they are a one-off.
- **[Picket](https://github.com/johanthegoatt/picket)**: the preserver. It now works out the fence preserver to protect bare timber, from the fence face area over the coverage (about 5 m2 a litre on sawn timber, which drinks more than a smooth board), and can do both sides and a paint's second coat.
- **[Subbase](https://github.com/johanthegoatt/subbase)**: the drainage fall. A new patio or drive has to slope so rain runs off away from the house, so it now works out the drop end to end and the drop per metre from the run and a gradient (patio about 1:80, path 1:60, driveway 1:40), flagging a fall too flat to drain. Pavingexpert falls guidance.

**29 November 2026**: one new project and twelve everyday tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Spoutwell](https://github.com/johanthegoatt/spoutwell)** works out the gutter size and the downpipes a roof needs to carry its rain away without spilling over the wall. Put in the roof size and pitch and it finds the effective catchment (the footprint plus half the upright face), the flow at 75 mm/hr, the smallest half-round gutter that carries it and how many downpipes it needs — splitting a big roof across outlets when one won't do, and showing how a centre outlet drains twice the roof of an end one. It draws a section through the slope, gutter and downpipe to scale, to Approved Document H / BS EN 12056-3. Drip the raindrop helps.
- **[Wattson](https://github.com/johanthegoatt/wattson)**: what's left to shift. On a night-rate (Economy 7) meter it now names the appliance with the most to save by moving it to the cheap hours, with the yearly figure, so load-shifting is a named thing and a pound amount, not a vague "use less at night".
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: the bottom shelf. Raw meat and fish can drip the bugs food poisoning comes from, so it now flags them when they're in the fridge and reminds you to keep them below ready-to-eat food (UK FSA / FoodSafety.gov); cured bacon counts as raw, cooked deli meat sits up top.
- **[Packfit](https://github.com/johanthegoatt/packfit)**: medicine and baby food. Mark a liquid as medicine or baby food and it's allowed through the cabin over 100 ml, as the UK CAA and TSA rules allow, with a reminder to declare it at the lane instead of being failed by the 100 ml limit.
- **[Recoup](https://github.com/johanthegoatt/recoup)**: the faulty-goods timeline. For a faulty UK purchase it now names which of the three Consumer Rights Act 2015 windows you're in — the 30-day right to reject, the 30-days-to-6-months repair window where the trader carries the burden of proof, or 6 months to 6 years where it flips to you.
- **[Layline](https://github.com/johanthegoatt/layline)**: the real price per m². It now shows what you actually pay per square metre of floor once the waste is in the price, so a cheaper roll that wastes more can be seen to land dearer, and gives the cut-pile run direction so a seam doesn't show as a light-and-dark stripe.
- **[Batchwise](https://github.com/johanthegoatt/batchwise)**: what doesn't scale straight. Multiply a recipe by three and the salt, raising agent, strong spices and flavourings taste far stronger per spoon than the flour, so on a big change it flags those lines with the cook's rule to go by taste (Serious Eats / Cook's Illustrated).
- **[GoodHours](https://github.com/johanthegoatt/goodhours)**: the shared window. It now names the longest unbroken stretch of the day where everyone's inside their working hours at once, in the organiser's time, and how wide it is — the band an ordinary meeting should sit in, or a clear "there isn't one" when the group's too spread out.
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: pocket money. For a household that ties chores to an allowance, set a rate per minute and each person's bar shows what they've earned for the week, following the rota so a fairer split of the work is a fairer split of the money.
- **[EvenUp](https://github.com/johanthegoatt/evenup)**: round-up tipping. Alongside the percentage it now shows the round-up option — bring the bill to a tidy number, the difference is the tip — with the effective percentage, so "just make it a round number" can be seen as mean or generous for the bill.
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: the waste trap. A multibuy only saves money if you use it before it goes off, so it now warns that a "3 for 2" you won't finish costs more per item you actually eat, not less.
- **[Prorate](https://github.com/johanthegoatt/prorate)**: the deposit cap. In pounds it checks the deposit against the Tenant Fees Act 2019 cap (five weeks' rent under £50k a year, six above), with a week's rent as the year over 52 — not the month split in four, which is where over-asks creep in.
- **[RoomCoat](https://github.com/johanthegoatt/roomcoat)**: cold and damp. The recoat waits assume a normal room, so it now stretches them for a cold or damp one (drying roughly doubles per 10 °C colder) and warns that below 10 °C most paint won't cure at all — warm the room first.

**26 November 2026**: one new project and seven everyday tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Floorwell](https://github.com/johanthegoatt/floorwell)** works out how much laminate or click-vinyl flooring to buy and how it sets out. Put in the room, your plank and the pack coverage, and it gives the packs (5% waste straight, 10% diagonal, 15% herringbone), the rows, and the fix for the thin last row against the far wall — rip the first row down to match so both edges are even. It adds the underlay rolls, the beading round the expansion gap, and the fitting points a floating floor lives or dies by: the 10 mm gap off every wall, the 300 mm staggered joints, and the 48-hour settle (Quick-Step / Pergo / BS 8203). Finn the floorboard helps.
- **[Radwell](https://github.com/johanthegoatt/radwell)**: the heat-pump question, backwards. Put in a radiator you already have and it works out the flow temperature your system would need for it to meet the room, inverting the EN 442 curve — so you can tell whether your existing rads will cope at 45 °C or need changing.
- **[Risewell](https://github.com/johanthegoatt/risewell)**: the handrail and the balustrade. It now works out the handrail height band and the fewest spindles along the raking length that keep every gap under the 100 mm sphere a child's head could pass through (Approved Document K / IRC guarding).
- **[Lawnwell](https://github.com/johanthegoatt/lawnwell)**: feed the ground first. The step people skip before seeding or turfing — a general fertiliser raked in — is now costed by weight and bag at the RHS rate, so the new grass has something to root into.
- **[Ampton](https://github.com/johanthegoatt/ampton)**: voltage drop down a long lead. Beyond the overload check, it now shows the voltage lost to a long thin lead (the plain resistance sum) and flags when a heater on the end of a reel falls outside the BS 7671 5% guide — shorten it, unwind it, or use thicker cable.
- **[Hangwell](https://github.com/johanthegoatt/hangwell)**: hanging over the sofa. When the furniture, not eye level, sets the height, it leaves the designer's hand-span of wall above the piece and works out the nail height from there, plus the art width that sits best over a given furniture width.
- **[Dropmatch](https://github.com/johanthegoatt/dropmatch)**: don't forget the paste. It now adds the packs of adhesive to buy alongside the rolls, reckoning one sachet covers about five rolls (a heavy paper drinks more).
- **[Picket](https://github.com/johanthegoatt/picket)**: fencing a slope. Give it the ground fall across the run and it steps the panels, working out the bay-to-bay drop and the gap under each panel for the gravel board — and flags when the step is more than a standard 150 mm board can cover.
- **[Trivet](https://github.com/johanthegoatt/trivet)**: no time to thaw. A cook-from-frozen option stretches the time by the USDA's at-least-50% and takes stuffing and thawing off the table, for the Sunday someone forgot to defrost.

**21 November 2026**: one new project and eight everyday tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Deckwell](https://github.com/johanthegoatt/deckwell)** works out what to buy and how to lay a timber deck. Put in the deck size and your board, and it gives the boards (with spares), the joists and their spacing, the screws, and the gaps that keep a deck from rotting or cupping — 400 mm joist centres for a square lay, 300 mm for a diagonal, a 5–8 mm board gap and the reminder to leave the underside breathing. It draws the deck to scale with the board rows and the joists underneath, to the TDCA builder's guidance. Dex the deck board helps.
- **[Ampton](https://github.com/johanthegoatt/ampton)**: the coiled cable reel. A reel left wound up can't shed its own heat, so it's safe at only about a third of its unwound rating; Ampton now derates a wound reel (to its printed figure if you have it, else a conservative third) and warns you to unwind it before anything heavy (ICEA layered ampacity).
- **[Dropmatch](https://github.com/johanthegoatt/dropmatch)**: what the pattern costs. It now shows how many extra rolls the pattern repeat adds over a plain paper, so while you're still choosing you can see that a smaller repeat or a free match would need fewer rolls.
- **[Lawnwell](https://github.com/johanthegoatt/lawnwell)**: ordering the topsoil. The bed volume is now broken into bulk bags and small 25 L bags so you can pick the way that suits the job, with an editable bulk-bag size.
- **[Parcelwise](https://github.com/johanthegoatt/parcelwise)**: Royal Mail weight bands. It now shows which price band a parcel falls in and how few grams you'd trim to drop to the cheaper band below (a Large Letter is 100/250/500/750 g).
- **[Barrow](https://github.com/johanthegoatt/barrow)**: getting it home. A vehicle picker turns the load weight into trips for a car, van or trailer and flags when even one load is over the payload, so you get it delivered instead of overloading — check your own plate.
- **[Picket](https://github.com/johanthegoatt/picket)**: mixing your own. Alongside the postmix bag range it now gives the post-hole concrete volume (holes about three times the post width), which is cheaper to mix or order ready-mix for on a long run.
- **[Subbase](https://github.com/johanthegoatt/subbase)**: compaction layers. A plate compactor only works through about 150 mm at a time, so a deep sub-base is now split into the number of layers to lay and whack down one at a time.
- **[Hangwell](https://github.com/johanthegoatt/hangwell)**: measure down from the ceiling. Give it the ceiling height and each nail is reported as a drop from the ceiling as well as a height off the floor, since most people hold the tape at the ceiling, not a skirting board that may not be level.

**20 November 2026**: one new project and six everyday tools sharpened, each change backed by a real rule or standard and shipped with tests.

- **New: [Treadwell](https://github.com/johanthegoatt/treadwell)** plans a home staircase you can actually build. Put in the floor-to-floor height and the tread depth you want, and it divides the climb into equal steps (the height is fixed, so the rise is rarely a round number and every step has to match), works out the pitch and the floor length the stair uses, draws it to scale, and checks it against the UK home-stair rules in Approved Document K: rise 150–220 mm, going at least 220 mm, pitch no steeper than 42°, and the 2× rise + going comfort band. It allows the relaxed 1800 mm loft-stair headroom and tells you if the flight runs past the floor length you have. Newt the newel post helps.
- **[Trivet](https://github.com/johanthegoatt/trivet)**: a fan (convection) oven option. A fan oven cooks hotter and faster at the same dial, so the roasting time is shortened by about a fifth, with the lower dial setting shown as the alternative that keeps the conventional timing (Dulux/Good Housekeeping conversion).
- **[Sizely](https://github.com/johanthegoatt/sizely)**: bra sister sizes. A cup's volume comes from the band and cup together, so a 34C is close to a 32D or a 36B; when the calculated size is out of stock or the band feels off, it lists the sister sizes a band either side.
- **[RoomCoat](https://github.com/johanthegoatt/roomcoat)**: recoat timing. It now tells you whether two coats fit in a day — matt emulsion recoats in about four hours, but a gloss on the woodwork needs the best part of a day, so its second coat is a next-day job (Dulux drying times).
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: the multibuy trap. A "3 for £5" can be cheapest per unit only because you take the whole deal, so when the per-unit winner needs a multibuy it now also points to the best single-buy price for anyone who only wants one.
- **[EvenUp](https://github.com/johanthegoatt/evenup)**: tip on the pre-tax subtotal. Enter the tax and the tip is worked out on the food and drink before tax, the etiquette standard (Emily Post), instead of on the taxed total the card machine defaults to.
- **[Divvy](https://github.com/johanthegoatt/divvy)**: the envy margin. Beyond a yes/no on fairness, the rent split now reports how much each person prefers their own room over the next-best, and the tightest of those margins, which says how robustly the fair split holds if someone's valuation shifts.

**19 November 2026**: one new project and six engineering tools sharpened.

- **New: [Radwell](https://github.com/johanthegoatt/radwell)** works out what size radiator a room needs. Put in the room and it gives the heat needed in watts and BTU, then the radiator you actually have to buy once your boiler or heat pump runs cooler than the test bench. A radiator's box number is measured at a 50°C water-to-room gap; a heat pump runs far cooler, so the same radiator gives out much less, and output falls with the gap by a power of about 1.3 (the EN 442 radiator exponent). Radwell does that sum, so on a heat pump it often tells you to buy roughly double the rated size. Rad the radiator helps.
- **[consistent-hash-lab](https://github.com/johanthegoatt/consistent-hash-lab)**: added multi-probe consistent hashing (Appleton & O'Reilly, 2015), one point per node plus k key probes, which reaches the ring's even load spread with a fraction of the memory and stays perfectly consistent on a node join.
- **[tail-latency-lab](https://github.com/johanthegoatt/tail-latency-lab)**: an order-statistics module for the maths behind a fan-out's tail, the expected maximum and quantiles of n latencies in closed form (so doubling the fan-out adds only about mean·ln2), each checked against a seeded Monte Carlo run.
- **[backoff-lab](https://github.com/johanthegoatt/backoff-lab)**: `moments()` gives the exact mean and variance of each backoff schedule from the uniform-range formulas, so you can compare full and equal jitter without running a simulation.
- **[idempotency-lab](https://github.com/johanthegoatt/idempotency-lab)**: the `409` sent while a request is still in flight now sets `Retry-After` to the lease actually left on it (RFC 9110), not a flat one second, so a client that honours it waits out the real request instead of hammering a held key.
- **[goodhours](https://github.com/johanthegoatt/goodhours)**: picking a city now sets that person's working week to the country's own, Sunday to Thursday across much of the Middle East and North Africa, so it won't drop a call on someone's weekend (the UAE moved to Mon–Fri in 2022, so it takes the default).
- **[cache-stampede-lab](https://github.com/johanthegoatt/cache-stampede-lab)**: a TTL-jitter option for the read-through cache, which spreads each key's expiry so a batch of keys written together (a cache warm, a deploy, a cron) doesn't expire in lockstep and stampede the database as a group.

**16 November 2026**: one new project and five improved.

- **New: [Risewell](https://github.com/johanthegoatt/risewell)** plans a flight of steps. Put in the floor-to-floor height and it splits the climb into equal steps — every step the same height is the rule people miss, because one odd step is what trips you — then works out the tread depth, the pitch and the total run, draws the flight in profile to scale, and ticks the result against the stair rules where you build: UK Building Regs Part K, or the US IRC. Newel the post helps.
- **[Setout](https://github.com/johanthegoatt/setout)** now checks a wall tile's weight against the background. It weighs the tile plus its adhesive per square metre and flags when that's over what a skimmed-plaster, plasterboard or plywood wall can safely hold (BS 5385-1), so you know when to board out before you tile.
- **[Parcelwise](https://github.com/johanthegoatt/parcelwise)** adds the Additional Handling fee. Couriers charge extra for a parcel that's awkward to move — one long side, a heavy box, or a length-plus-girth over a lower line — even when it isn't a full oversize, which catches people out. Now flagged with the reason.
- **[Packfit](https://github.com/johanthegoatt/packfit)** checks power banks and spare batteries. They must travel in the cabin, never the hold; it works out the watt-hours from the mAh rating and says whether it's fine (up to 100 Wh), needs the airline's OK (100–160 Wh) or isn't allowed (over 160 Wh), to the IATA and FAA rules.
- **[Divvy](https://github.com/johanthegoatt/divvy)** splits the standing charge fairly. An energy bill has a fixed standing charge you pay whatever you use, so Divvy now splits that part equally and the usage by room share, instead of lumping the whole bill together.
- **[Readyby](https://github.com/johanthegoatt/readyby)** reminds you to take the joint out of the fridge. A roast put in fridge-cold cooks unevenly and runs long, so the timeline now opens with a "lose the chill" step 30–60 minutes before it goes in, held to the two-hour food-safety limit.

**15 November 2026**: one new project and five improved.

- **New: [Hangwell](https://github.com/johanthegoatt/hangwell)** plans where to hang your pictures. Put in the frame sizes and the wall, and it gives the exact nail height off the floor (galleries hang the middle of a picture at eye level, and the nail goes above the middle because the wire lifts the frame), spaces a row evenly by lining the frames up on their centre lines, flags a wide or heavy frame for two hooks, and says what fixing the wall needs for the weight. It draws the wall to scale with every nail marked. Tack the thumbtack helps.
- **[Subbase](https://github.com/johanthegoatt/subbase)**: a sharp-sand laying course for block paving and slabs, the bedding layer that sits on top of the sub-base and is easy to forget when ordering, worked out over the same area.
- **[Brushup](https://github.com/johanthegoatt/brushup)**: a textured-surface setting that cuts the paint coverage, since a textured or rough wall holds paint in the relief so a litre covers less, down to 55% for bare brick or pebbledash.
- **[Picket](https://github.com/johanthegoatt/picket)**: a trellis topper that buys taller posts (the post has to clear the fence, the trellis and the buried depth) and adds one trellis panel per bay to the list.
- **[Draper](https://github.com/johanthegoatt/draper)**: works out the heading tape (curtain tape) to buy, which is sold by the metre, the full top width of each curtain plus a turn-under each end, for a taped heading.
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: 5 x 7 in and A5 print sizes, and a tip for which paper fits the most copies of your photo so you print the fewest sheets.

**13 November 2026**: one new project and nine improved.

- **New: [Picket](https://github.com/johanthegoatt/picket)** turns the length of fence you want into the shopping list: how many panels and posts to buy, how long the posts need to be, how many bags of postmix to set them in, and the gravel boards and caps to finish it. It counts one more post than panels, sizes the post from a buried third of its height, and shows the cut on the last panel. Perry the post helps.
- **[Subbase](https://github.com/johanthegoatt/subbase)**: a job picker that fills in a sensible sub-base depth, from a garden path to a driveway, going deeper on soft ground and calling for a membrane under the stone.
- **[Barrow](https://github.com/johanthegoatt/barrow)**: a mulch-depth check that flags too thin or too deep and warns off the "mulch volcano", mulch piled against a stem or trunk, which rots the bark.
- **[Wattson](https://github.com/johanthegoatt/wattson)**: one tap fills the unit rate and standing charge from the current Ofgem price cap, so you can work out running costs without digging out a bill.
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: added the Malaysia (35 x 50 mm) and Taiwan passport photo sizes.
- **[EvenUp](https://github.com/johanthegoatt/evenup)**: a round-to-whole-amounts option on the settle-up so nobody sends odd pennies, with the rounding shared so it still balances to zero.
- **[Brushup](https://github.com/johanthegoatt/brushup)**: picks the number of coats from what you're painting over, including the watered-down mist coat that bare new plaster needs first.
- **[Divvy](https://github.com/johanthegoatt/divvy)**: each person now sees how their room's fair rent compares with a plain even split, so the premium for the big room and the discount for the small one are clear.
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: a fridge-temperature check against the 0 to 5°C safe band, since the keep times only hold if the fridge is cold enough.
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: the unit price now matches the shelf ticket, per kg or per litre for big packs and per 100 g or 100 ml for small ones.

**7 November 2026**: one new project and seven improved.

- **New: [Ampton](https://github.com/johanthegoatt/ampton)** adds up everything plugged into one wall socket or extension lead and says whether it's within the 13-amp (about 3,000-watt) limit or heading for an overload. It catches the four-way trap (a lead is rated for the whole lead, not per socket), flags the high-power appliances that are best on their own socket, and warns about daisy-chaining one lead into another. Jack the plug helps. [Try it](https://ampton.johanthegoat.xyz).
- **[Divvy](https://github.com/johanthegoatt/divvy)**: a council tax line that knows the student disregard, so an all-student house is exempt, one counted adult gets the 25% single-person discount, and the bill is shared only among the non-students.
- **[Prorate](https://github.com/johanthegoatt/prorate)**: a rent-change mode for when the rent rises partway through a month, splitting the month between the old and new rate across the methods and showing what the increase adds.
- **[Recoup](https://github.com/johanthegoatt/recoup)**: an online cooling-off cancellation now waives the restocking fee, which can't be charged within the 14 days under the Consumer Contracts Regulations 2013, refunds the standard outbound delivery, and shows the extra 14 days you have to post it back.
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: a 2-hour rule check for food left out of the fridge, with the shorter 1-hour limit on a hot day, from the USDA "danger zone" guidance.
- **[Batchwise](https://github.com/johanthegoatt/batchwise)**: a yeast-swap card between instant, active dry and fresh (the 1 : 1.25 : 3 ratio by weight), with a note on whether the new kind needs dissolving first.
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: a chore's typical minutes now fill in from its name (vacuum, bins, dishes and the rest), from published cleaning-time guides, until you set your own.
- **[Dropmatch](https://github.com/johanthegoatt/dropmatch)**: full-height doors now take whole strips off the roll count, since there's no wall above a door to paper, while windows still don't because the offcuts cover them.

**6 November 2026**: one new project and seven improved.

- **New: [Trivet](https://github.com/johanthegoatt/trivet)** works out what time to put the roast in so dinner lands on the table on time and cooked through. Tell it what you're cooking, the weight and when you want to eat, and it counts back to the oven time, gives the time it comes out and the temperature to cook to, and, if it's frozen, when to start thawing. A clock is only an estimate, so it leans on the temperature. Pip the thermometer helps. [Try it](https://trivet.johanthegoat.xyz).
- **[Layline](https://github.com/johanthegoatt/layline)**: a "by the pack" option for hard flooring (laminate, LVT, engineered board), working out the packs from the room area plus a cutting margin that's bigger for a diagonal or herringbone lay and a little more in a small room.
- **[Sizely](https://github.com/johanthegoatt/sizely)**: a glove-size converter from the hand's circumference, where the size is simply that measurement in inches and the S–XL band leans smaller for women and larger for men.
- **[Packfit](https://github.com/johanthegoatt/packfit)**: a powders check for flights to or through the US, flagging any powder of 350 ml / 12 oz or more that can be pulled at security and is safer in the hold.
- **[Parcelwise](https://github.com/johanthegoatt/parcelwise)**: bills on the box the courier actually measures, rounding each side up to the next whole centimetre or inch, which can nudge the chargeable weight into the next kilo.
- **[Draper](https://github.com/johanthegoatt/draper)**: a stack-back estimate, how far the open curtains bunch, so the pole can run that far past the glass and the curtains don't sit over the window and lose light.
- **[Setout](https://github.com/johanthegoatt/setout)**: an edge-trim count from the exposed tile edge, in whole trim lengths with a little spare for mitres, for an edge that ends in the open, wraps a corner or frames a reveal.
- **[Readyby](https://github.com/johanthegoatt/readyby)**: a preheat step, turning the oven on ahead of the first dish so a cold oven doesn't run the timings long, and a little longer for a hotter oven.

**3 November 2026**: one new project and five improved.

- **New: [Dropmatch](https://github.com/johanthegoatt/dropmatch)** works out how many rolls of wallpaper a room really needs. A patterned paper needs more than "width times height" says, because every strip has to begin at the same point in the design so the strips line up, so each drop is cut up to a whole pattern repeat longer than the wall and the offcut is waste. Dropmatch gives the drops, the rolls, the waste and a spare, and shows how a straight match and a half-drop (which wastes more) differ. Sweep the smoothing brush helps. [Try it](https://dropmatch.johanthegoat.xyz).
- **[RoomCoat](https://github.com/johanthegoatt/roomcoat)**: a deep red, bright yellow or orange now adds a coat, since those pigments cover poorly and paint makers flag them as needing extra coats (a grey undercoat helps too).
- **[Batchwise](https://github.com/johanthegoatt/batchwise)**: a high-altitude baking card, giving the usual adjustments above 3,000 ft (a little less leavening and sugar, a little more liquid, a hotter oven) in bands, from the Colorado State Extension and King Arthur figures.
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: a weekly time cap per person, a soft limit so a housemate who can only spare half an hour gets the lighter load and the rest pick up the slack, without a job ever being left undone.
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: added the Thailand visa (35×45 mm) and Vietnam e-visa (40×60 mm, white background) photo sizes, the Vietnam one a taller 4×6 cm shape.
- **[Sizely](https://github.com/johanthegoatt/sizely)**: a hat-size converter from the head's circumference, giving the US, UK and EU sizes and the S–XL band, where EU is the circumference in cm and the US is the hat's diameter in inches.

**31 October 2026**: one new project and six improved.

- **New: [Parcelwise](https://github.com/johanthegoatt/parcelwise)** works out what a courier will really charge to post a parcel. Couriers bill on the greater of the weight and the box size, so a light thing in a big box costs a fortune; Parcelwise shows the volumetric (box-size) weight, which one you'll be billed on, how much air you're paying for, and the smaller box that would stop it. Boxy the box helps. [Try it](https://parcelwise.johanthegoat.xyz).
- **[Setout](https://github.com/johanthegoatt/setout)**: a window or door now comes off the tiled area, with the ring of cut tiles around its edge added back, since the offcut is usually too small to reuse.
- **[Layline](https://github.com/johanthegoatt/layline)**: a stairs calculator for a straight flight, working out the running metres off the roll from the tread, riser and nosing of each step, with the pile running down the stairs.
- **[Sizely](https://github.com/johanthegoatt/sizely)**: a ring-size converter, anchored on the ISO 8653 inner circumference (the exact EU/ISO number), giving the US number and UK letter from a finger measurement or a known size.
- **[Packfit](https://github.com/johanthegoatt/packfit)**: a cabin-liquids 3-1-1 check, flagging any bottle over 100 ml and warning when even compliant ones won't fit the one clear bag (a US quart or the EU 1-litre).
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: an exact print-resolution readout, the dpi your photo prints at against the 300 and 600 dpi bars, plus a warning when it's under the country's online-form minimum pixel size.
- **[Readyby](https://github.com/johanthegoatt/readyby)**: a "finished early?" keep-warm panel, holding a dish safely above 60°C in a warm oven, tented while it rests, or under the 2-hour rule, with a warning when the hold runs too long.

**30 October 2026**: one new project and seven improved.

- **New: [Draper](https://github.com/johanthegoatt/draper)** works out how much fabric to make your curtains: the metres to order, how many widths to join, the cut length of each drop and the waste, from the track width, the drop and the heading style. A curtain is gathered, so it needs far more fabric than the window is wide, cut off a roll in whole widths. Bobbin the spool helps. [Try it](https://draper.johanthegoat.xyz).
- **[Wattson](https://github.com/johanthegoatt/wattson)**: the tracked appliances are now placed against a typical home, using Ofgem's 2026 Typical Domestic Consumption Values, so a year's kWh reads as low, about average or high (and against an Economy 7 home when a night rate is set).
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: handles "£X each when you buy N" multibuys (a per-unit price you only get at the quantity), telling it apart from a lump "2 for £3" by the word "each".
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: added the Singapore and South Korea passport-photo sizes, both 35×45 mm with the smaller 25–35 mm head height.
- **[Divvy](https://github.com/johanthegoatt/divvy)**: flags a deposit above the Tenant Fees Act 2019 cap for England (five weeks' rent, or six at £50,000 a year or more), so you catch an unlawful deposit before you pay it.
- **[Prorate](https://github.com/johanthegoatt/prorate)**: type the part-month figure your landlord actually quoted and it says which method it matches, or that it's more than any fair split.
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: each food now knows whether its date is about safety or quality, so a tracked item near its date says "eat it or freeze it now" for raw meat and dairy, or "usually fine a little after" for bread and produce, following the FSA's use-by vs best-before split.
- **[Recoup](https://github.com/johanthegoatt/recoup)**: a faulty return no longer has a restocking fee taken off; a faulty item is a full refund by law (Consumer Rights Act 2015), and the line now says so.

**28 October 2026**: one new project and six improved.

- **New: [Layline](https://github.com/johanthegoatt/layline)** works out how much carpet or vinyl to buy off a fixed-width roll, which way to run it, where any seam ends up and how much gets trimmed off. It tries the roll both ways round and prefers the one that covers the room in a single piece, because a seam is the thing people regret. Rollo the roll picks the run. [Try it](https://layline.johanthegoat.xyz).
- **[Readyby](https://github.com/johanthegoatt/readyby)**: the pull temperature now allows for carryover, so you take a roast out of the oven a few degrees early and let it coast up to the doneness you wanted while it rests, instead of overshooting.
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: a "Thawed it" button restarts the clock on a frozen item's fridge life, so a chicken that kept for months in the freezer now shows the day or two it really has once defrosted.
- **[Recoup](https://github.com/johanthegoatt/recoup)**: an online return window now counts from the day the parcel arrives, not the day you ordered, following the Consumer Contracts Regulations where the cancellation period runs from delivery.
- **[Sizely](https://github.com/johanthegoatt/sizely)**: added kids' clothes, sized by the child's height (the one fixed number) with the US and UK age equivalents alongside.
- **[Packfit](https://github.com/johanthegoatt/packfit)**: added the free under-seat personal item for American and United, the extra bag you get on top of the carry-on and the only free one on a US Basic Economy fare.
- **[Wattson](https://github.com/johanthegoatt/wattson)**: a washing machine, tumble dryer or dishwasher now shows the cost of a single load next to the yearly figure, the way their energy labels are quoted.

**25 October 2026**: one new project and five improved.

- **New: [Setout](https://github.com/johanthegoatt/setout)** works out how many tiles a floor or wall needs, with the right spares, and where to start laying them so you don't finish on a thin sliver cut against the wall. Chip the tile plans the job. [Try it](https://setout.johanthegoat.xyz).
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: ranks tinned food on its drained weight, not the net weight in brine, so you aren't paying for the water it sits in.
- **[Divvy](https://github.com/johanthegoatt/divvy)**: splits the deposit in proportion to each person's rent, not equally, since the deposit is set as a multiple of the rent and the small room shouldn't carry the same share.
- **[Prorate](https://github.com/johanthegoatt/prorate)**: a rent quoted per week, four weeks or year is turned into the right monthly figure first (per week is times 52 over 12, not times 4) before it prorates.
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: added the China visa (33x48 mm) and Philippines (35x45 mm) photo sizes, each with its own head-size band.
- **[Wattson](https://github.com/johanthegoatt/wattson)**: adds the VAT on the bill, the reduced 5% rate UK domestic energy carries, so the headline is what you actually pay.

**24 October 2026**: one new project, five improved, and Packfit now live.

- **New: [Sizely](https://github.com/johanthegoatt/sizely)** turns a US, UK or EU size into the others, or reads your size off a measurement, for shoes and clothes. It leans on the measurement because fit, not price, is the top reason clothes get sent back. Tam the tape measure helps. [Try it](https://sizely.johanthegoat.xyz).
- **Now live: [Packfit](https://github.com/johanthegoatt/packfit)** checks a bag against an airline's cabin or hold limit and says exactly how much to shave off or lift out. Stow the suitcase helps. [Try it](https://packfit.johanthegoat.xyz).
- **[EvenUp](https://github.com/johanthegoatt/evenup)**: Cash App and Venmo handles now fill in the amount on the pay link (and Venmo picks up the trip name), the same as PayPal and Monzo already did.
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: lay the photo sheet out on A4 or US Letter and run it off on an ordinary printer, not just a 4x6 photo print.
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: mark a chore as someone's own and it always goes to them, still counting towards their share; tick two people and they share just that one.
- **[Batchwise](https://github.com/johanthegoatt/batchwise)**: change the pan and it now guides the bake time too, since a deeper tin bakes slower and a wider one faster, with a time to start checking.
- **[RoomCoat](https://github.com/johanthegoatt/roomcoat)**: bare or new woodwork now adds a wood-primer coat before the topcoats, as its own line on the shopping list.

**22 October 2026**: one new project and six projects improved.

- **New: [Readyby](https://github.com/johanthegoatt/readyby)** gets every dish ready at the same time. It works backwards from your serving time, builds in the rest for the meat, flags when two oven dishes want different heat, and names the temperature to check the joint with. Ding the kitchen timer keeps you company. [Try it](https://readyby.johanthegoat.xyz).
- **[Recoup](https://github.com/johanthegoatt/recoup)**: extended holiday return windows, so a gift bought in November can go back into January, using the big shops' published holiday policies.
- **[Divvy](https://github.com/johanthegoatt/divvy)**: split shared bills equally on top of the rent, so each housemate sees the real monthly cheque, not just the room rent.
- **[Snapsize](https://github.com/johanthegoatt/snapsize)**: added Australia and India passport photo sizes, each with its official head-size band.
- **[Prorate](https://github.com/johanthegoatt/prorate)**: a short-let mode that prices a whole fixed-term tenancy, a part-month at each end and the full months between, three ways at once.
- **[Wattson](https://github.com/johanthegoatt/wattson)**: a "used" setting for each thing, so a space heater or air conditioner is costed for the months it actually runs, not all year.
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: a "use it or freeze it" nudge that works out the last day you can still freeze something to save it.

**19 October 2026**: one new project and four projects improved.

- **New: [Recoup](https://github.com/johanthegoatt/recoup)** tracks the last day you can take things back, counts down the days, and knows the return rights the law gives you on top of the shop's own policy. Fetch the dog keeps an eye on the dates. [Try it](https://recoup.johanthegoat.xyz).
- **[Wattson](https://github.com/johanthegoatt/wattson)**: add a cheaper night rate (Economy 7) and tick what you run overnight, and it charges those at the night rate and shows what moving them to the cheap hours saves over a year.
- **[Siphon](https://github.com/johanthegoatt/siphon)**: points out when two subscriptions do the same job, like two music apps or two cloud drives, and adds up what the pair costs a year.
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: compare concentrates fairly by typing what the bottle makes, so it ranks on the price per made-up litre, not the price per bottle.
- **[Fridgewise](https://github.com/johanthegoatt/fridgewise)**: type the date printed on a pack and say if it's a use-by or a best-before, and it gives the right advice for each, safety for a use-by and quality for a best-before.

**18 October 2026**: one new project and four projects improved.

- **New: [Fridgewise](https://github.com/johanthegoatt/fridgewise)** keeps a list of what's in your fridge, freezer and cupboard and sorts it by what to eat first, using published food storage times so less gets thrown away. Frost the fridge looks worried when something needs eating today. [Try it](https://fridgewise.johanthegoat.xyz).
- **[EvenUp](https://github.com/johanthegoatt/evenup)**: add a tip or service charge to a cost and it's shared the same way as the bill, so whoever had more pays a little more of it.
- **[Siphon](https://github.com/johanthegoatt/siphon)**: shows how much each subscription has actually cost so far, per one and as a total, because people guess their subscription spend far too low.
- **[Wattson](https://github.com/johanthegoatt/wattson)**: puts the carbon next to the cost, turning a year's electricity into kilograms of CO₂ and an easy "like driving X miles".
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: mark a chore someone can't do at all, like a child and bleach or a bad back, and it never lands on them unless nobody else can take it.

**17 October 2026**: one new project and four projects improved.

- **New: [Wattson](https://github.com/johanthegoatt/wattson)** adds up what each thing in your home costs to run for a year, counts the standby you forget about, and keeps the daily standing charge on its own so you see what you can actually change. Watt the meter buzzes when the year lands. [Try it](https://wattson.johanthegoat.xyz).
- **[Shelf Check](https://github.com/johanthegoatt/shelf-check)**: type a loyalty or member price and it ranks on what you'd really pay with the card, and says when the card changes which pack is the best buy.
- **[Batchwise](https://github.com/johanthegoatt/batchwise)**: a new oven temperature card converts a recipe's heat between a normal oven and a fan oven, in °C, °F and gas mark.
- **[RoomCoat](https://github.com/johanthegoatt/roomcoat)**: enter the paint already in the cupboard and it comes off the shopping list, so you buy around it instead of adding to the pile.
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: mark a whole week someone is away and they drop off the rota for it, without it counting against their fair share.

**16 October 2026**: one new project and three projects improved.

- **New: [Prorate](https://github.com/johanthegoatt/prorate)** works out part-month rent three ways at once for a mid-month move, shows the gap between the methods, and adds up the full cheque you write on day one. Kee the key jingles when the numbers land. [Try it](https://prorate.johanthegoat.xyz).
- **[Photo Fit](https://github.com/johanthegoatt/photo-fit)**: added Australia, Japan, India e-Visa/OCI and China presets, each carrying the size, head band and file limits from the issuing authority.
- **[ChoreShare](https://github.com/johanthegoatt/choreshare)**: a chore no longer lands on the same person two turns running while someone else is free, so the worst jobs actually rotate.
- **[Batchwise](https://github.com/johanthegoatt/batchwise)**: the gram chart now covers almond flour, cornmeal, cream cheese, molasses, dates, semolina and shredded coconut from King Arthur's weights.

**15 October 2026**: one new project and four projects improved.

- **New: [GoodHours](https://github.com/johanthegoatt/goodhours)** finds a meeting time that lands inside everyone's working day across time zones, warns you before clocks change, and writes the invite in each person's own time. Sol the sun turns into a sleepy moon when a time is the middle of the night for someone. [Try it](https://goodhours.johanthegoat.xyz).
- **[Velocity Lens](https://github.com/johanthegoatt/velocity-lens-java)**: plans the sprint from your own backlog CSV and packs it for the most value instead of grabbing the top scores first, with a reason for every task left out.
- **[Workflow CLI Kit](https://github.com/johanthegoatt/workflow-cli-kit)**: README checks no longer count headings inside code examples or empty sections, and runbooks are built from the project's real scripts and package manager.
- **[Hollow Purple](https://github.com/johanthegoatt/gojo-hollow-purple-web)**: hand gestures now work at any angle and any distance from the camera, and the camera says why it couldn't start.
- **[SAT0RU](https://github.com/johanthegoatt/sat0ru-main)**: keeps both hands when the tracker labels them the same side, and the backup gesture reader works with a tilted hand.
<!-- updates:end -->

---

### Tech stack

**Languages**

<p>
  <img src="https://img.shields.io/badge/TypeScript-a2a8b0?style=flat-square&labelColor=08090a&logo=typescript&logoColor=3178c6">
  <img src="https://img.shields.io/badge/JavaScript-a2a8b0?style=flat-square&labelColor=08090a&logo=javascript&logoColor=f7df1e">
  <img src="https://img.shields.io/badge/Python-a2a8b0?style=flat-square&labelColor=08090a&logo=python&logoColor=3776ab">
  <img src="https://img.shields.io/badge/Rust-a2a8b0?style=flat-square&labelColor=08090a&logo=rust&logoColor=ffffff">
  <img src="https://img.shields.io/badge/Go-a2a8b0?style=flat-square&labelColor=08090a&logo=go&logoColor=00add8">
  <img src="https://img.shields.io/badge/Kotlin-a2a8b0?style=flat-square&labelColor=08090a&logo=kotlin&logoColor=7f52ff">
  <img src="https://img.shields.io/badge/Java-a2a8b0?style=flat-square&labelColor=08090a&logo=openjdk&logoColor=ffffff">
  <img src="https://img.shields.io/badge/C++-a2a8b0?style=flat-square&labelColor=08090a&logo=cplusplus&logoColor=00599c">
  <img src="https://img.shields.io/badge/SQL-a2a8b0?style=flat-square&labelColor=08090a&logo=postgresql&logoColor=4169e1">
  <img src="https://img.shields.io/badge/WGSL-a2a8b0?style=flat-square&labelColor=08090a&logo=webgpu&logoColor=005a9c">
</p>

**Front end**

<p>
  <img src="https://img.shields.io/badge/React-a2a8b0?style=flat-square&labelColor=08090a&logo=react&logoColor=61dafb">
  <img src="https://img.shields.io/badge/Next.js-a2a8b0?style=flat-square&labelColor=08090a&logo=nextdotjs&logoColor=ffffff">
  <img src="https://img.shields.io/badge/Tailwind-a2a8b0?style=flat-square&labelColor=08090a&logo=tailwindcss&logoColor=06b6d4">
  <img src="https://img.shields.io/badge/Vite-a2a8b0?style=flat-square&labelColor=08090a&logo=vite&logoColor=646cff">
  <img src="https://img.shields.io/badge/Three.js-a2a8b0?style=flat-square&labelColor=08090a&logo=threedotjs&logoColor=ffffff">
  <img src="https://img.shields.io/badge/WebGL-a2a8b0?style=flat-square&labelColor=08090a&logo=webgl&logoColor=990000">
  <img src="https://img.shields.io/badge/WebGPU-a2a8b0?style=flat-square&labelColor=08090a&logo=webgpu&logoColor=005a9c">
</p>

**Back end and data**

<p>
  <img src="https://img.shields.io/badge/Node.js-a2a8b0?style=flat-square&labelColor=08090a&logo=nodedotjs&logoColor=5fa04e">
  <img src="https://img.shields.io/badge/PostgreSQL-a2a8b0?style=flat-square&labelColor=08090a&logo=postgresql&logoColor=4169e1">
  <img src="https://img.shields.io/badge/Drizzle-a2a8b0?style=flat-square&labelColor=08090a&logo=drizzle&logoColor=c5f74f">
  <img src="https://img.shields.io/badge/SQLite-a2a8b0?style=flat-square&labelColor=08090a&logo=sqlite&logoColor=003b57">
  <img src="https://img.shields.io/badge/Redis-a2a8b0?style=flat-square&labelColor=08090a&logo=redis&logoColor=ff4438">
  <img src="https://img.shields.io/badge/Express-a2a8b0?style=flat-square&labelColor=08090a&logo=express&logoColor=ffffff">
  <img src="https://img.shields.io/badge/IndexedDB-a2a8b0?style=flat-square&labelColor=08090a&logo=googlechrome&logoColor=ffffff">
</p>

**ML and vision**

<p>
  <img src="https://img.shields.io/badge/TensorFlow.js-a2a8b0?style=flat-square&labelColor=08090a&logo=tensorflow&logoColor=ff6f00">
  <img src="https://img.shields.io/badge/ONNX%20Runtime-a2a8b0?style=flat-square&labelColor=08090a&logo=onnx&logoColor=ffffff">
  <img src="https://img.shields.io/badge/MediaPipe-a2a8b0?style=flat-square&labelColor=08090a&logo=google&logoColor=4285f4">
  <img src="https://img.shields.io/badge/OpenCV-a2a8b0?style=flat-square&labelColor=08090a&logo=opencv&logoColor=5c3ee8">
  <img src="https://img.shields.io/badge/PyTorch-a2a8b0?style=flat-square&labelColor=08090a&logo=pytorch&logoColor=ee4c2c">
</p>

**Platform and tooling**

<p>
  <img src="https://img.shields.io/badge/Vercel-a2a8b0?style=flat-square&labelColor=08090a&logo=vercel&logoColor=ffffff">
  <img src="https://img.shields.io/badge/Docker-a2a8b0?style=flat-square&labelColor=08090a&logo=docker&logoColor=2496ed">
  <img src="https://img.shields.io/badge/Git-a2a8b0?style=flat-square&labelColor=08090a&logo=git&logoColor=f05032">
  <img src="https://img.shields.io/badge/GitHub%20Actions-a2a8b0?style=flat-square&labelColor=08090a&logo=githubactions&logoColor=2088ff">
  <img src="https://img.shields.io/badge/Playwright-a2a8b0?style=flat-square&labelColor=08090a&logo=playwright&logoColor=2ead33">
  <img src="https://img.shields.io/badge/Electron-a2a8b0?style=flat-square&labelColor=08090a&logo=electron&logoColor=47848f">
  <img src="https://img.shields.io/badge/Android-a2a8b0?style=flat-square&labelColor=08090a&logo=android&logoColor=3ddc84">
  <img src="https://img.shields.io/badge/Figma-a2a8b0?style=flat-square&labelColor=08090a&logo=figma&logoColor=f24e1e">
</p>

---

### The numbers

<p align="center">
  <img height="170" alt="GitHub stats" src="./profile/stats.svg">
  <img height="170" alt="Top languages" src="./profile/top-langs.svg">
</p>

<p align="center">
  <img height="165" alt="Commit streak" src="https://streak-stats.demolab.com?user=johanthegoatt&hide_border=true&background=08090a&ring=5b9dff&fire=5b9dff&currStreakNum=f2f3f5&sideNums=f2f3f5&currStreakLabel=5b9dff&sideLabels=a2a8b0&dates=7b828b&stroke=1d2024">
</p>

---

### Contributions

<p align="center">
  <img width="100%" alt="Contribution snake" src="./profile/snake.svg">
</p>

---

### Trophies

<p align="center">
  <img alt="Trophies" src="./profile/trophy.svg">
</p>

---

<!-- Coding time: uncomment once WakaTime has recorded a few days of hours.
     Needs "Display coding activity publicly" enabled at wakatime.com/settings/profile

### Coding time

<p align="center">
  <img alt="WakaTime stats" src="https://github-readme-stats.vercel.app/api/wakatime?username=johanthegoatt&layout=compact&langs_count=8&hide_border=true&bg_color=08090a&title_color=5b9dff&text_color=a2a8b0&custom_title=Where%20the%20hours%20go">
</p>

-->

<p align="center">
  <a href="https://johanthegoat.xyz"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-5b9dff?style=flat-square&labelColor=08090a&logo=safari&logoColor=white"></a>
  <a href="mailto:alphonsobraga67@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-a2a8b0?style=flat-square&labelColor=08090a&logo=gmail&logoColor=ea4335"></a>
  <a href="https://github.com/johanthegoatt"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-a2a8b0?style=flat-square&labelColor=08090a&logo=github&logoColor=white"></a>
</p>
