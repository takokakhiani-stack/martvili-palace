# Martvili Palace Hotel — demo website

Static site (no build step): open `index.html` or serve the folder, e.g. `python3 -m http.server`.

Pages: index, rooms, gallery, location (d3 globe), sights (interactive map), tours, tour-3day.
Languages: KA / EN / RU (runtime translator). Note: `img/reel.mp4` is not included (file too large to export); the tour page falls back to `img/reel.jpg`.
Map coordinates on the sights page are approximate except Martvili and Gurdzemi.

## Tours (template)

Every tour page is built from one record in `data/tours.json` and opened as `tour.html?id=<id>`.
The tours list (`tours.html`) and the tour choice in the booking form are built from the same file,
so adding a record adds a new tour everywhere, with the same design (sun arc per day, stops, photos,
hourly chart, distances, postcards). `tour-3day.html` only redirects to `tour.html?id=martvili-3day`.

Texts are objects `{ "ka": "…", "en": "…", "ru": "…" }`. In day titles, `*…*` marks the highlighted words.
Main fields of a tour record:

- `id`, `title`, `card` (`title`, `text`, `badge`, `tags[]`, `image`, `image_alt`) — the card on tours.html
- `video` (`poster`, `src` per language, `label`, `tag`, `heading`, `text`) — optional
- `heading` [line 1, line 2], `intro`, `departure` (`label`, `text`, optional), `included[]`, `groups[]`
- `days[]`: `title`, `info`, `note`, `start`, `end`, `back_hour`,
  `stops[]` (`title`, `info`, `text`, `tag`, `image`, `image_position`, `color`) — the sun moves across the stops,
  `schedule[]` (`from`, `to` in hours, `type`: tour | meal | highlight | picnic, `label`, `info`)
- `schedule_from`, `schedule_to`, `schedule_legend` (per type), `schedule_intro`, `schedule_note`, `schedule_aria`
- `distances[]` (`km`, `name`), `cards_heading` [line 1, line 2], `cards_intro`, `cards[]` (`title`, `text`, `from`, `color`)
- `home` (true/false) and `home_order` — which tours appear in the tour block of the home page (index.html), and in what order.
  With more than one, the home page shows a switcher above the block; with none marked, the first tour is shown.

Any number of days works (1, 2, 3, 7…): each day gets its own sun arc panel and its own lane in the hourly chart,
and any number of stops per day. Optional parts that are left out are hidden on the page
(`schedule_intro` falls back to a general sentence).

## Transfer route map (template)

`transfer.html` (`transfer.html?from=<route id>`) is built from `data/transfer-routes.json`, the same way tours come from `data/tours.json`.
Each record in `routes[]` is one airport route: it gets a card under the map and its own animated drive to the hotel.
Each record in its `places[]` is one pin with its photo. So the admin panel only has to add, change or remove records
in this file; adding a route record adds a new route, adding a place record adds a new pin with its photo.

Texts are objects `{ "ka": "…", "en": "…", "ru": "…" }`.

Route record: `id` (used in the URL), `order` (card order), `title`, `subtitle`, `places[]`.

Place record, listed in travel order (first = airport, last = hotel):

- `id`, `name`, `text` — pin title and the short line in its photo card
- `lat`, `lng` — where the pin stands
- `images[]` — photo paths (e.g. `images/routes/…jpg`); the card shows all of them, a click opens a photo full size
- `type`: `start` (airport), `end` (hotel) or `place`
- `on_route`: `true` — the road goes through this point; `false` — the road passes by and only the pin lights up with its photo
- `popup_at` (`lat`, `lng`, optional) — the point on the road where the car opens this place's photo (for places off the road)
- `card_two_photos` (optional) — show the first two photos side by side

The road between `on_route` places is fetched from OSRM (OpenStreetMap routing). If that service is unreachable,
the page uses the saved line in `data/routes-geo.json` (by route `id`), or straight segments for a route that has none there.
