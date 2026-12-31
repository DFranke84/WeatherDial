# WeatherDial

One see-through weather panel for the Windows desktop. It pulls the forecast for your exact
spot from up to 15 sources, shows how far they agree, and puts your own weather station's
live readings on top.

Made for the US (the National Weather Service supplies warnings, the official forecast and the
forecasters' discussion). Elsewhere everything else still works.

![Hourly](docs/screenshots/hourly.png)

## What it shows

- **Clock:** the time and date at the top right.
- **Now:** your own station (Tempest) if you have one, else the nearest official station,
  else the model. Shows wind and gusts, humidity and dew point, pressure and its 3-hour trend,
  rain today, UV and solar, sunrise and sunset, moon, air quality and lightning.
  - Hover **Sun · moon** for first and last light, how long today's daylight is, how much you
    gain or lose over the next 7, 14 and 30 days, the longest and shortest day, and the next
    full and new moon.
  - Under the temperature: the **change over the last hour** (▲ red = warming, ▼ blue =
    cooling) and the feels-like temperature.
  - **Forecast** high for today and low for tonight (the average of the best-rated sources) and **So far**: the
    actual high / low your station has measured since midnight, with the times they
    happened. Hover for the exact readings.
  - The Pressure box also shows the **change over the last hour** (e.g. +0.012/hr); hover
    for the last hour and last 3 hours.
- **Warnings:** National Weather Service alerts for your spot appear as a banner across the
  top (red for warnings, amber for advisories). Click it to read the full alert and what to do.
  - **Windows notification** when a *new* alert is issued (bottom-right corner; it never takes
    focus, so it's safe while gaming). Click it to bring the panel in front for 20 seconds with
    the alert open. The same alert never notifies twice, even after a restart, unless its end time or severity changes. Choose which
    alerts notify you with `alert_notify` (default: moderate and up).
  - **Lightning nearby** (Tempest): a notification when your station detects lightning within
    `lightning_notify_miles` (default 10 mi) in the last 15 minutes, e.g. "⚡ Lightning 6 mi
    away: 3 strikes within 10 mi in the last 15 min". During a storm it then stays quiet for
    `lightning_quiet_minutes` (default 30), unless strikes come within half the distance.
    Instant with the hub listener; with Weather Display it comes from the Tempest cloud (needs
    the token), checked every 5 minutes.
  - **Tray icon:** a red ⚠ badge while any alert is active or lightning was near in the last 30
    minutes; hover the icon for the alert names and the lightning distance.
    Tray menu → **Show weather alerts** brings the panel up with them, and **Test alert
    notification** shows what a notification looks like.
- **Next 2 hours** *(AccuWeather MinuteCast, optional)*: e.g. "Rain starting in 6 min", with
  a 2-hour bar (blue rain, white snow, purple ice).
- **Hourly:** a 48-hour or 7-day chart. It shows the forecast line (the average of the best-rated sources,
  starting from your station's actual reading), a shaded band for the range of all sources, feels-like (dotted),
  chance of rain or snow (blue bars for rain, white for snow), wind, night shading and the
  freezing line. A blue **now** line (with a dot on the temperature line) marks the current
  moment. Under the chart, a list describes each hour in words (sky, feels-like, chance of
  rain or snow, wind and humidity, plus UV and air quality when they matter); it fills the
  rest of the panel and scrolls. The chart grows with the panel too.
  **‹** goes back in time, 48 hours or 7 days per click: the temperature your station measured (solid,
  with the high and low marked)
  against what was forecast a day ahead (dotted, with the range of the sources shaded; for the first weeks
  that's the five global models), the sky, the rain or snow that fell and the wind, with
  the low, high, totals and average forecast miss above the chart, and the list newest hour first.
  **›** goes forward and **now** returns to the forecast. It starts with about the last 4 weeks from the
  Tempest cloud (without a token: about a week from the nearest airport) and keeps up to 400 days.
  Your station doesn't see the sky and misses most snow, so past sky icons and snow amounts are the
  Open-Meteo model's estimates.
- **16-Day:** the average of the best-rated sources for each day (see below), with a coloured dot for how well they
  agree, and the chance of rain or snow. Hover a day's bar for what the bar, its colours and the end ticks mean.
  With a Visual Crossing key: a blue **ICE** tag on days where freezing rain or ice is
  expected for 3 hours or more (with at least a 50% chance of precipitation), an amber or red
  **⚡** tag when the severe-storm risk is 30 or more out of 100, and a description for days
  the NWS wording doesn't reach. Click the day for the details.
- **Month:** a calendar. Forecast days show the icon, high/low (the same averages as 16-Day),
  chance of rain or snow (or the snow amount) and a colour strip; past days show the
  high and low your station measured that day, midnight to midnight, with how far the day-before
  forecast was off (its low is compared with that night's, see below). A red ▲ marks the month's
  warmest high and a blue ▼ its coldest low. ‹ › change month; hover a day for more; click a
  forecast day to open it on the 16-Day tab. The whole month always shows; make the panel
  taller and the calendar goes on into the next month with as many weeks as fit
  (double-click the bottom edge to fit just the month).
  Past the 16-day forecast the calendar goes on with **normals**: the typical high and low
  for each date at your spot (1991–2020 averages of Open-Meteo's historical archive; faded,
  dashed days). **↗ warmer / ↘ colder** marks the weeks the seasonal outlook (Open-Meteo's
  ECMWF seasonal forecast, 51 runs, about 45 days) leans warmer or colder than normal; no
  arrow means no clear lean. Day-by-day forecasts have little skill beyond about two weeks,
  so these are shown as "what's typical" and "which way it leans", not as a forecast.
- **Compare:** WeatherDial's own forecast on top, with its score and rank (such as #2 of 13), then every
  source's highs and lows, or chances of rain and snow, side by side, plus the current readings from
  your station, the nearest airport and the model.
- **Most accurate source** (top of Compare): the best source overall and for forecasts made
  1 to 5 days ahead, next to WeatherDial's own score on the same days. Hover a row for the
  full ranking.
- **Accuracy** (Compare and Sources): a badge per source showing how close its forecasts
  have come to what your own station measured, over a period you choose (default 30 days),
  for forecasts made 1 to 5 days ahead (you pick). **Temperature | Rain & snow** at the top
  switches Compare and the badges to each source's chance of rain or snow. See *How accuracy is scored* below.
- **Radar:** an animated loop of the last 80 minutes, starting on the newest frame.
  ⏸ Pause / ▶ Play, ◀ ▶ to step one frame at a time, **Latest** to jump to the newest frame
  (pausing is remembered).
- **Gauges:** your station as instruments, in five styles (your choice is remembered):
  - *Barometer*: laid out like the classic Rainmeter "WeatherStation" barometer. A white
    aneroid face with *Stormy, Rain, Change, Fair, Very Dry* in Old English lettering,
    29 / 30 / 31 inches with half-inch "5"s, a millibar ring, and the "falling denotes
    weather deterioration / rising denotes weather improvement" text. The dark needle is the
    pressure now and the gold needle 24 hours ago. The red needle pivots below the centre on
    a °C / °F thermometer (today's low and high marked). Four corner dials show Feels like,
    Humidity, Wind and today's Precip.
  - *Dials*: temperature (today's low and high ticks), pressure (24 h and 3 h ago ticks and
    the 3-hour change), humidity with dew point, and a wind compass with gusts.
  - *Tubes*: a mercury thermometer (°F / °C, today's low and high arrows), a mercury
    barometer (inches / mb, 24 h and 3 h ago arrows) and a rain gauge (today's rain, with
    yesterday's total as a dashed line).
  - *24 h graphs*: pressure, temperature (low and high marked) and wind (average line, gust
    bars) for the last 24 hours. The temperature graph also has a **dotted line: the forecast
    made a day ahead** for each hour, with the average miss at the top right. Hover for the
    reading (and the forecast) at any time.
  - *72 h*: the same three graphs over the last 3 days, for slow pressure falls and warming
    or cooling trends. Needs the Tempest token for the full 3 days at once; otherwise it fills
    in from WeatherDial's own readings while it runs.
  - **ⓘ How to read** opens a short guide for the style shown, including what rising and
    falling pressure usually mean. The gauges and graphs
    grow with the panel when you make it bigger.
- **Health** *(AccuWeather indices, optional)*: today and the next 4 days for health
  (arthritis, sinus, migraine, asthma, COPD, cold, flu, dry skin, pollen, mold, dust) and for
  outdoors and home (hiking, hunting, fishing, skiing, snow days, driving, lawn mowing,
  composting, field readiness, soil moisture, mosquitoes, pests, clothes drying, stargazing,
  home energy, dog walking). Green is good for you or for that activity, yellow is so-so, red
  is poor or risky.
- **Forecaster:** the written forecast discussion from your NWS office.
- **Sources:** which sources are working, with sign-up links for the optional keys and an
  on/off switch for each source.
- **Compact mode:** just current conditions plus 4 days.

| 16-Day | Compare sources | Radar |
|---|---|---|
| ![16-Day](docs/screenshots/daily.png) | ![Compare](docs/screenshots/compare.png) | ![Radar](docs/screenshots/radar.png) |

| Health (AccuWeather) | Forecaster's discussion | Sources |
|---|---|---|
| ![Health](docs/screenshots/health.png) | ![Forecaster](docs/screenshots/forecaster.png) | ![Sources](docs/screenshots/sources.png) |

| Hourly, looking back 48 hours | Hourly, looking back 7 days |
|---|---|
| ![Looking back 48 hours](docs/screenshots/hourly-past.png) | ![Looking back 7 days](docs/screenshots/hourly-past-week.png) |

| Compare: rain and snow | Hover Sun · moon |
|---|---|
| ![Rain and snow](docs/screenshots/compare-rain.png) | ![Sun and moon](docs/screenshots/sun-moon.png) |

| Compact mode | Without a weather station or any keys |
|---|---|
| ![Compact](docs/screenshots/compact.png) | ![No station or keys](docs/screenshots/no-extras.png) |

| Light theme, made wider |
|---|
| ![Light and wide](docs/screenshots/light-wide.png) |

| Gauges: Barometer | Gauges: Dials (light) | Gauges: How to read |
|---|---|---|
| ![Barometer](docs/screenshots/gauges-classic-big.png) | ![Dials](docs/screenshots/gauges-light.png) | ![Help](docs/screenshots/gauges-help.png) |

| Gauges: Tubes | Gauges: 72 h graphs | Month calendar |
|---|---|---|
| ![Tubes](docs/screenshots/gauges-tubes.png) | ![Graphs](docs/screenshots/gauges-graphs.png) | ![Month](docs/screenshots/month.png) |

The optional parts (MinuteCast, Health, lightning and so on) appear only when their key
allows them. Without any keys the panel looks like the "Without a weather station" picture above and still works fully.

### Hidden extras

| Click a day (16-Day) | Hover the hourly chart | Hourly: 7 days | Right-click menu |
|---|---|---|---|
| ![Day details](docs/screenshots/daily-open.png) | ![Hourly tooltip](docs/screenshots/hourly-hover.png) | ![7 days](docs/screenshots/hourly-7day.png) | ![Menu](docs/screenshots/menu.png) |

- **Click a day** in 16-Day for the NWS day and night forecast text, sun times, UV, snow and
  rain amounts, gusts, and every source's numbers for that day. Click it again to close it.
- **Hover** the hourly chart to see that hour's details and each source's temperature.
- **Hover a cell** in Compare to see how far that source is from WeatherDial's forecast. Hover the
  WeatherDial and Spread rows for what they mean.
- **Hover the agreement dot** in 16-Day to see the warmest and coldest highs and how many
  sources there are.
- **Hover the Lightning box** to see the distance of the last strike.
- **Hover the Wind box** to see today's and yesterday's highest wind and gust and when they
  happened. With the Tempest token this comes from your station's full history; without it,
  from what WeatherDial saw while running (it says so).
- **Hover Sun · moon** for the daylight you'll gain or lose over the next 30 days, the longest
  and shortest day, and the next full and new moon.
- **Hover Rain today** to see yesterday's rain and the totals for this month and this year.
  With the Tempest token they come from your station's own records (complete); without it,
  WeatherDial adds up each day's rain it has seen, and says from which date.
- **Hover a square** on the Health tab to see that day's rating.

## How it behaves

Drag it anywhere, on any monitor. It sits behind your other windows, never takes
focus (safe while gaming), and has no taskbar button, just a tray icon. It remembers its spot,
size and tab, hides while its monitor is off, and comes back when the monitor is on again.

## Install

1. Download the folder (or unzip it) somewhere permanent, e.g. `C:\WeatherDial`.
2. Double-click **`Install.bat`**. It installs Python and pywebview if they're missing, then
   asks a few questions:
   - **Your location:** in Google Maps, right-click your house, click the numbers at the top
     of the menu to copy them, and paste. It checks the spot with the National Weather
     Service and tells you the nearest town.
   - **Name** to show on the panel (e.g. Home, Cabin).
   - **Tempest token** (optional, only if you have a Tempest station): tempestwx.com →
     Settings → Data Authorizations → Create Token. It checks the token and finds your station.
   - **Tempest hub** on your home network? WeatherDial then listens to it for live readings.
   - **Extra forecast keys** (all optional; press Enter to skip each one).
3. The panel starts. **The first time, Windows may ask whether Python may use the network.
   Tick *Private networks* and click *Allow*.** That lets WeatherDial hear your Tempest hub.
4. From then on, start it with **`Start.bat`**, or right-click the tray icon and tick
   **Start with Windows**.

Run `Install.bat` again any time to change your answers (press Enter to keep each one).
`Install.bat check` only reports what's installed and changes nothing.

### If you have a Tempest weather station

- **Live readings (every few seconds):** WeatherDial listens to the Tempest hub on your home
  network, the same broadcast the Tempest app uses. No internet, no account and no other
  program needed. The PC just has to be on the same network as the hub.
- **With the token as well,** you also get lightning, yesterday's rain, today's strongest
  gust, the last 24 hours for the gauges and graphs, the accuracy scores straight away, and
  Tempest's own forecast as one more source.
- **No Weather Underground or Weather Display needed.** If you *do* run Weather Display, it
  already listens to the hub, so setup offers to read Weather Display's file instead.

### Without a weather station

Everything still works, with the nearest airport standing in for your station:

- **Current conditions** come from the nearest airport, about once an hour (or from the model if
  no airport reports). Rain today, sunlight and lightning are mostly blank.
- **Accuracy scores** compare the forecasts with the highs and lows the nearest US airport
  measured. WeatherDial downloads the last week of its readings from the National Weather
  Service, so the PC doesn't have to stay on, and the first scores show up right away. They show
  who's best at the airport, which can differ a little from your own yard.
- **Rain and snow** are checked against the airport's official daily record.
- **"So far" and the gauges' graphs** only cover the time WeatherDial has been running.
- **Outside the US,** or when no airport is found, only days WeatherDial watched itself are
  scored: from midnight to 9 am the next day, with no gap over an hour.

If you use a station through the hub or Weather Display but have no Tempest token, days WeatherDial watched
from start to finish are scored against your station, and the airport fills in the others.

## Settings: `config.json`

| Setting | What it does |
|---|---|
| `name` | The name shown top-left, e.g. `Home`. |
| `lat`, `lon` | Your location in decimal degrees. West longitudes are negative, e.g. `-114.3`. Tip: right-click your house in Google Maps and click the numbers to copy them. |
| `refresh_minutes` | How often the no-key sources (NWS and Open-Meteo) refresh, at least every 2 minutes. Keyed sources keep their own safe pace (see the table below), so this can't use up a key's daily limit. |
| `tempest_udp` | `true` = listen to a Tempest hub on the home network for live readings (set by setup). `false` = don't. |
| `tempest_station_id` | Your Tempest station (set by setup from your token). |
| `weather_display_dir` | Optional. The Weather Display folder, only if Weather Display runs your station (see below). |
| `tempest_udp_port` | Optional, default 50222: the port the Tempest hub broadcasts on. |
| `index_groups` | Optional. Which AccuWeather indices the Health tab shows, and in which groups, e.g. `{"Health": [21, 30, -14], "Outdoors": [3, 20, 13]}`. Run `python weather.py --indices` to list every index with its number. |
| `sources_off` | Optional. Sources that are switched off, e.g. `["AccuWeather MinuteCast"]`. Easiest to change with the switches on the Sources tab. |
| `accuracy_backfill_days` | Optional, default 30. How many past days to fill in for the accuracy scores when you first start (the global models' past forecasts from Open-Meteo, and your Tempest's actual highs and lows). Without a Tempest token the airport's readings go back about a week. |
| `alert_notify` | Which weather alerts pop up a Windows notification: `"severe"` (only Severe and Extreme, e.g. most warnings), `"moderate"` (default; also most watches and advisories), `"all"` (also minor statements) or `"off"`. Every alert still shows on the panel and the tray icon. |
| `lightning_notify_miles` | Notify when your Tempest detects lightning within this many miles (default 10). `0` = off. |
| `lightning_quiet_minutes` | After a lightning notification, wait this long before the next one (default 30), unless strikes come within half the distance. |
| `source_minutes` | Optional. How often a particular source refreshes, overriding the pace in the table below, e.g. `{"AccuWeather": 10}`. Use the name shown in the Sources tab; the minimum is 2. Check that source's daily limit first. AccuWeather, for example, uses 2 requests per refresh, so every 10 minutes is about 288 a day. |

Setup writes this file for you with **every setting listed** (the defaults for the ones it
didn't ask about) and a `_help` section at the bottom that explains each one. If a newer
version of WeatherDial adds a setting, it's added to your file with its default the next time
WeatherDial starts; your own values are never changed. The same goes for new key names in
`keys.json`.

To change settings, run `Install.bat` again, or right-click the panel → **Edit location…** to
open the file in Notepad. Changes to location and keys are used from the next refresh; changes
to the Tempest settings after restarting WeatherDial.

## Using it

- **Move:** drag the top bar or the current-conditions area.
- **Taller or shorter:** drag the small handle on the bottom edge. Double-click it to fit the
  tab you're looking at exactly. The height is remembered and never goes past the screen.
- **Wider or narrower:** drag the right edge (a handle appears when the mouse is over the
  panel). The hourly chart, radar map, 16-Day bars and tables stretch to fit, and the chart
  shows more hour labels when there's room. Double-click the handle for the normal width.
- **Light or dark:** right-click → **Theme: Dark / Light / Match Windows**. "Match Windows"
  follows Windows' own light/dark setting and changes with it. The radar map has a light
  and a dark version too.
- **Right-click** the panel for its menu: Lock position, Compact / Full size, Small / Medium /
  Large, Theme, Refresh now, Edit API keys…, Edit location…, **Restart WeatherDial** (close and
  start again, e.g. after updating its files or changing a setting that needs a restart), Close
  WeatherDial.
- **The tray icon** (a sun and cloud, with a red ⚠ while a weather alert is active) has the
  same options, plus **Show weather alerts**, **Test alert notification** and **Start with
  Windows**.
- **Updates:** your station is re-read and the panel redrawn every 15 seconds (scrolled tabs keep their place, and the chart doesn't redraw while you hover over it). **Refresh now** won't download the
  same source more than once every 2 minutes.

## Sources

The no-key sources alone give 6 forecasts (NWS plus 5 global models); Open-Meteo's blend of
the models supplies the hourly detail but isn't counted twice. Each key you add is one more
forecast in the average.

| Source | Key (name in `keys.json`) | Gives | Refreshes |
|---|---|---|---|
| National Weather Service (api.weather.gov) | none | Official 7-day and hourly forecast, alerts, nearest station's readings, forecast discussion | `refresh_minutes` |
| Open-Meteo | none | NOAA GFS, ECMWF, DWD ICON, Canada GEM and UK Met Office models (up to 16 days), air quality, UV, sun times; normals for each date (1991–2020) and the seasonal outlook for the Month calendar | `refresh_minutes`; models hourly, air quality every 30 min, seasonal outlook every 6 h, normals once |
| Open-Meteo's archives | none | **Accuracy history** (past forecasts of the five models, for the accuracy scores; without a Tempest token also the nearest airport's readings, from the National Weather Service) and **Past forecasts** (looking back on the Hourly chart, and the dotted "forecast a day ahead" line there and on the Gauges graphs until WeatherDial has saved its own) | every 6 h and every hour |
| ACIS, the NOAA-supported climate data service (rcc-acis.org) | none | **Rain and snow record**: the nearest airport's official daily rain and snow, for scoring the chances of rain and snow. It's asked for airports in a wide box around you, not for your exact location | every 3 h |
| RainViewer + Esri map | none | Radar | when you open the Radar tab |
| Your Tempest hub (home network) | none | Your station live: temperature, humidity, wind, pressure, rain, UV, lightning | every 15 s (the hub sends every 3 s to 1 min) |
| Weather Display (instead of the hub) | none | The same, read from Weather Display's `sentwurapiddata.txt` | every 15 s |
| Tempest cloud | `tempest_token`: tempestwx.com → Settings → Data Authorizations → Create Token | Lightning, yesterday's rain, rain this month and year, the last 72 hours, Tempest's own 10-day and hourly forecast. Also the live readings if the hub can't be heard (every 5 min). | every 5 min |
| Weather.com | `weathercom`: free for Weather Underground station owners, at wunderground.com/member/api-keys | weather.com's 5-day forecast (this key doesn't include hourly or 7/10-day) | every 30 min |
| AccuWeather | `accuweather`: developer.accuweather.com (free trial, then paid plans) | 15-day and up to 120-hour forecast, depending on your plan (it checks once a day what the plan allows, so an upgrade is picked up automatically) | every 60 min (2 requests each, ~48 a day). The trial allows 500 a day and paid plans more, so set `source_minutes` to refresh it faster. |
| AccuWeather MinuteCast | same `accuweather` key; in the trial, then a paid add-on | Rain or snow minute by minute for the next 2 hours. If your plan doesn't include it, Tomorrow.io's next hour is shown instead (with that key), else the bar is hidden. | every 30 min (~48 a day; the trial allows 50) |
| AccuWeather indices | same `accuweather` key | Health & lifestyle ratings for 5 days (Health tab). Hidden if your plan doesn't include it. | every 6 hours |
| Pirate Weather | `pirateweather`: free at pirate-weather.apiable.io | 8-day and hourly forecast | every 30 min |
| WeatherAPI.com | `weatherapi`: free at weatherapi.com | 14-day and hourly forecast (3 days on the free plan after the trial) | every 30 min |
| Visual Crossing | `visualcrossing`: free at visualcrossing.com | 15-day and hourly forecast; a description for each day (fills days 8–15 where the NWS wording stops), freezing rain / ice and severe-storm flags, snow amount and snow on the ground. Each refresh is 1 of the free plan's 1,000 records a day, so hourly uses about 24. The free plan asks for a credit, shown on the Sources tab. | every 60 min |
| Tomorrow.io | `tomorrowio`: free at tomorrow.io | About 5-day and hourly forecast; **rain or snow minute by minute for the next hour** (shown in the MinuteCast bar whenever AccuWeather MinuteCast isn't available); ice expected from freezing rain or sleet and snow on the ground, in the day details. About 96 calls a day (the free plan allows about 500). Credit shown on the Sources tab. | every 15 min |

**Adding a key:** right-click the panel → **Edit API keys…**, paste the key between the
quotes, and save. It's used from the next refresh.

**Switching a source off:** use its switch on the **Sources** tab. WeatherDial then stops
contacting it and using its data, but keeps its key and past accuracy scores, so you can
switch it back on any time. Handy for parts of a plan you don't have, e.g. AccuWeather
MinuteCast and indices after the trial. Hover a source's name to see where it
comes from, what it's used for and what happens when it's off.

- **NWS (official)** also supplies the weather alerts and their notifications, and **Your
  Tempest** the highs, lows and rain that forecasts are scored against (the nearest airport's are used when it's off), so those two ask for a
  second click.
- The **five global models** arrive in one free download: switching one off leaves it out of
  the averages, and switching all five off stops the download.
- **Open-Meteo** is always on, because the panel is built on it (local time, the list of
  hours, sunrise and sunset). Its own forecast only counts if every other forecast is off.

`config.json` and `keys.json` stay on your PC and are never uploaded (they're git-ignored).

**When a key stops working** (an expired trial, or a daily limit reached), the **Sources** tab
says so ("key refused: expired trial or wrong key?" or "too many requests today"). The panel
keeps working with the other sources. If a source fails briefly, its last good forecast stays
in use and the source shows yellow. A refused key is tried again only every 6 hours, and any
other failure at the source's normal pace, so a dead key never eats into a daily limit.
Sources shows when it will try again. MinuteCast and Health disappear by themselves when
AccuWeather stops allowing them, e.g. after a trial.

**Tempest hub and Weather Display:** only one program can listen to the Tempest hub's
broadcast (UDP port 50222). Normally that's WeatherDial. If Weather Display already does it,
setup offers to read Weather Display's file instead, with no clash and no firewall prompt.
Without the Tempest token, the pressure trend and the 24-hour gauges fill in from
WeatherDial's own readings, so give them a few hours after the first start.

**Weather.com** gives its free key only to people whose weather station uploads to Weather
Underground. Weather Display can do that upload for you.

## How the numbers are worked out

- **Daily high and low** = the average of the best-rated half of the sources that forecast
  that day (see *Best-rated sources* below), unless you switch that off. The
  low is the **overnight low**: how cold it gets after that day's high before it warms up again
  (6 pm to 9 am), so tonight's low belongs to today. The NWS, AccuWeather and Weather.com give it
  that way; for the others it's worked out from their hourly forecast. Past the end of a source's
  hourly forecast its next day's midnight-to-midnight low stands in. After about 6 pm the NWS
  drops today's high, so it's filled from its forecast made yesterday (marked in the tooltips and
  with * in a day's details).
- **Chance of rain or snow** (each day) = the average of every source's chance. Once enough days
  are scored, sources whose chances have been better count more (see *Chances of rain and snow*
  below).
- **Agreement dot** (16-Day): green when all sources' highs and lows are within 5°, yellow
  within 10°, red when they're further apart. A red dot means the forecast is uncertain.
- **Thin marks on a 16-Day bar:** the coldest low and the warmest high that any source
  predicts.
- **Compare colours:** each cell is high/overnight low. A **red** number is 4° or more **warmer** than
  that day's average; a **blue** one is 4° or more **colder**. White is within 4°. In the
  *Rain & snow* view, blue is a chance 25 points or more above the average, red 25 or more below.
- **Yest.** (Compare): what each source said yesterday for **today** (its last forecast of the day). Compare it
  with the *Today* column to see what has changed since; hovering a cell spells it out. The colours are the same
  as in the other cells. In the *Rain & snow* view it's the chance each source gave. A narrow panel leaves out
  the 8th day of the temperature table to make room.
- **Purple source name** (Compare): the source whose forecast for yesterday, made the day
  before, came closest to the high and low your station measured (ties share it). Hover any
  source's name to see what it said and how far off it was. This is one day only; the
  accuracy badge covers the whole period you chose.
- **Spread (highs):** the warmest minus the coldest high for that day.
- **Hourly line:** for each hour, the average of the best-rated sources' forecasts, picked
  and weighted like the 16-Day highs and lows (plain average when the Compare switch is off). Near now the
  line starts at your station's actual reading and blends back into the forecast over the next
  6 hours, so a source that's running warm or cold this morning doesn't pull the line away from
  reality. Hover an hour to see the average and how far it was moved. Sky, icons and rain
  chances still follow the NWS hourly forecast where it has one (about 6 days), then
  Open-Meteo's blend. The shaded band is the range of all sources for that hour; the dotted
  forecast-vs-actual line on the Gauges tab records this average as it stood a day ahead.

## How accuracy is scored

- Every few minutes WeatherDial saves each source's forecast for the next 5 days. The one a
  source made **the day before** a date is its *next-day forecast* for that date.
- Once a day and its night are over (9 am the next morning), it records the **actual** high and
  overnight low your station measured (6 pm to 9 am, the same hours the forecast lows cover; the
  Month tab's past days show the midnight-to-midnight low instead, which isn't scored): from the
  Tempest cloud history if you have the token (complete, minute by minute), otherwise from
  WeatherDial's own readings if it ran all day and night with no gap over an hour, or else from
  the nearest airport's readings (see *Without a weather station*).
- The badge is the average miss over the period you pick: **±3.3°** means that source's
  next-day high and low were 3.3° off on average. Lower is better. The colour shows its rank
  among the sources over that period: green is the most accurate, red the least.
- Only days with both a high and an overnight low are scored. **n/a** means the source's forecast
  doesn't go that many days ahead (some free plans are short), **too new** that it has fewer than
  3 scored days.
- **Hover a badge** for details: the miss on highs and lows separately, whether that source
  tends to run warm or cold at your place, and its rank. Hover **Accuracy ⓘ** for an
  explanation.
- **Choose the period** with the *over the last … days* box (7, 14, 30, 60, 90, 180 or 365;
  default 30), and **how far ahead** with the *… days ahead* box: 1 scores the forecasts made
  the day before, 5 those made five days before. Both choices are remembered.
- **Each forecast day uses its own range,** whatever the boxes show: tomorrow's sources are
  picked and weighted by their 1-day-ahead scores, the day after by 2-day scores, and so on;
  day 5 and beyond use 5-day scores (WeatherDial saves forecasts up to 5 days ahead). A
  source that's excellent for tomorrow but weak a week out counts accordingly. The hourly line
  does the same for each hour's day.
- **Getting started:** the five global models' 1-day-ahead scores are filled in at once for the
  last 30 days from Open-Meteo's archive of past runs (2 to 5 days ahead build up as WeatherDial
  saves them; until a range has 7 days of scores, the nearer range's scores are used). The
  other sources (NWS, AccuWeather, Weather.com, Pirate Weather, Visual Crossing, WeatherAPI,
  Tomorrow.io and Tempest's own forecast) start scoring from the day WeatherDial first saves
  their forecasts.
- **WeatherDial's own score** (the scoreboard and the WeatherDial row on Compare) is a replay: for each past day, the
  method below is run on the forecasts saved for that day, with the sources rated only on days
  that were already over when those forecasts were made. A source is listed once it has 7 days
  and at least 70% of the replayed days. For WeatherDial's rank each source is compared with it on
  the days both have. The scoreboard skips the first days, when WeatherDial had too little history to
  rate the sources, while the list below it uses every scored day; a note appears when the two differ.
- The history is kept in `data/verify/` (about a year).

**Chances of rain and snow** are scored too (*Rain & snow* at the top of Compare and Sources):

- Each day's chance is checked against whether it did rain or snow (0.01" or more), midnight
  to midnight. The score is the typical miss in points, with big misses weighing extra (the
  square root of the Brier score): 80% on a wet day misses by 20, on a dry day by 80. Lower is
  better; always saying 50% scores ±50.
- Rain comes from your own station if you have one, else from the nearest airport. A Tempest misses most snow, so on days cold enough for snow
  (low of 36° or less) the nearest airport's official record counts as well.
- A source is scored after 14 days with at least 3 wet and 3 dry ones. Past chances can't be
  downloaded, so this starts from the day you first run a version that has it.
- Once 3 sources are scored, the daily chance on every tab becomes a weighted average: better
  sources count more (between ⅓ and 3 times a typical one), using the last 90 days (or your
  period, if longer) at the matching number of days ahead. All sources stay in, and scores
  from few days are pulled toward the typical one, because a few weeks of rain are partly luck.
  The *Use the best-rated sources* switch turns this off too.
- Hourly chances aren't scored; they still follow the NWS.

**Best-rated sources** (on by default; switch: *Use the best-rated sources* on the Compare
and Sources tabs). Each day's high and low, and each hour of the line, then use only the
better half of the sources that reach that day, ranked by accuracy at your station:

- At least 3 sources are always used (all of them when only 3 or fewer reach a day). Near
  days get the top-rated sources; far days, where fewer sources reach, use the best of the
  ones that do, so there are no gaps or one-source days.
- A source with less than 7 days of history ranks as a typical source.
- The chosen sources are averaged with the more accurate ones counting more:

- A source's weight is 1 ÷ (its average miss)². With a 3.3° miss it counts about three times
  as much as a source with a 5.6° miss.
- It's kept between ⅓ and 3 times a typical source's weight, so no single source takes over.
- The ranking and weights follow the period chosen in the accuracy box.
- Hover a badge to see that source's share of the average for the day that far ahead (tomorrow
  for 1), or that it isn't used.
  Hover a cell in the **WeatherDial** row on Compare to see which sources were used and the plain average of
  all of them. On the Hourly chart, unused sources are greyed in the tooltip.

## How fresh is each part?

With the default settings. "Checks" is how often WeatherDial asks; the source itself may
update less often.

| Part | WeatherDial checks | The data itself |
|---|---|---|
| **Now** from your Tempest (hub or Weather Display) | every 15 s, and the panel redraws every 15 s | wind every 3 s, the rest every minute |
| Lightning, yesterday's rain, today's max wind (Tempest cloud) | every 5 min | minute by minute |
| Nearest airport reading (NWS) | `refresh_minutes` | about once an hour |
| NWS warnings | `refresh_minutes` | as soon as they're issued |
| NWS forecast and hourly forecast | `refresh_minutes` | a few times a day |
| Forecaster discussion | `refresh_minutes` | 2 to 4 times a day |
| Global models (GFS, ECMWF, ICON, GEM, UK) | every 60 min | every 6 to 12 hours |
| Open-Meteo blend (hourly detail, sun times) | `refresh_minutes` | hourly |
| Air quality | every 30 min | hourly |
| AccuWeather forecast | 60 min (or `source_minutes`) | hourly |
| AccuWeather MinuteCast | every 30 min; hidden when over 45 min old | minute by minute |
| AccuWeather Health | every 6 hours | daily |
| Weather.com, Pirate Weather, WeatherAPI | every 30 min | hourly or so |
| Tomorrow.io (forecast and next hour) | every 15 min | hourly; next hour minute by minute |
| Visual Crossing | every 60 min | hourly or so |
| Radar | when the Radar tab opens, then every 10 min while it's showing | a new frame every 10 min |
| Accuracy history (backfill) | every 6 hours | new actuals once a day |
| Rain and snow record | every 3 hours | once a day |

The **Sources** tab shows how long ago each source was last downloaded.

## Troubleshooting

- **Panel not showing:** it sits behind other windows. Minimize them or press Win+D. Look
  for the sun-and-cloud icon in the tray (it may be under the tray's ^ arrow).
- **A source is red or grey in Sources:** grey means no key; red shows the reason next to it.
- **"No broadcast heard from a Tempest hub yet"** (Sources tab): Windows' firewall is blocking
  Python, or the PC isn't on the same network as the hub. Open *Windows Security → Firewall &
  network protection → Allow an app through firewall*, find **Python** and tick **Private**.
  Then right-click the panel or the tray icon → **Restart WeatherDial**. Until then, "Now"
  comes from the Tempest cloud (with the token) or the nearest airport.
- **The location is wrong:** run `Install.bat` again and paste the right numbers.
- **No alert notifications:** check `alert_notify` in `config.json` isn't `"off"`, and that
  Windows notifications are on (*Settings → System → Notifications*). Focus assist / Do not
  disturb holds notifications back while you game or present; they wait in the notification
  centre. Tray menu → **Test alert notification** shows whether they get through.
- **It closed by itself:** see `weatherdial.log` in the WeatherDial folder.
- **Starting a second copy** does nothing; only one runs at a time.

## Files

- `app.py`: the desktop panel (window, tray icon, local server on port 8791).
- `weather.py`: fetches every source and works out the averages. Run `python weather.py`
  to test them from a console.
- `panel.html`: the panel itself.
- `python app.py --server`: a preview in a normal browser at
  http://127.0.0.1:8791/panel.html?preview (only while the panel isn't running).
- `setup_config.py`: the questions `Install.bat` asks (writes `config.json` and `keys.json`).
- `config.example.json`, `keys.example.json`: what those two files look like.
- `data/`: cached downloads (made by the app); `data/verify/` holds the accuracy history.
- `positions.json`: where the panel sits and its size, tab and settings (made by the app).
- `weatherdial.log`: messages and errors when it runs without a console.

## Requirements

Windows 10 or 11, an internet connection, Python 3.13 or newer, and
[pywebview](https://pywebview.flowrl.com/). `Install.bat` installs Python and pywebview if
they're missing.

## License

MIT. See [LICENSE](LICENSE).
