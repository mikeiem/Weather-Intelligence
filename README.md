# Weather Intelligence

**What is the weather going to do, and how will it affect my day?**

Weather Intelligence is a decision-support weather app, not just another forecast. It turns the forecast into plain answers: what to plan around today, when to be outside, whether your drive is safe, which place has the best week, and what happens if conditions change.

**▶ Live app: https://mikeiem.github.io/Weather-Intelligence/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. Open the live link, or download the file and double-click it.

## Features

### 1. My day: weather impact dashboard
- **Heads up:** official US National Weather Service alerts for your place, with what to do. If a tornado, severe thunderstorm, flash flood or snow squall warning is nearby, the app works out whether that storm is heading your way and about when it could arrive.
- **Radar:** the last hour, animated, with distance rings and warning areas outlined. Mainland US uses NWS radar; elsewhere uses RainViewer. The colors are chosen to work for color-blind people. Rain or snow in the next 6 hours is shown in 15-minute steps.
- **Storms and the next 7 days:** heavy rain, snow, ice, strong wind, thunderstorms and extreme heat or cold, picked out of the forecast for any place in the world.
- Eight impact cards, each with an hour-by-hour chart: rain over the next 24 hours, wind gusts, UV exposure, visibility and fog, temperature swings, thunderstorm and lightning risk, **air quality (AQI)**, and heat and cold.
- An overall **impact score**, a plain-English summary of your day ("Dry until 3 PM, then rain…"), the **best time to be outside**, and **what to bring**.
- An animated sky behind the current conditions (rain, snow, stars, lightning, fog).

### 2. 24-hour timeline
One horizontal chart with temperature and feels-like, cloud cover, rain or snow amount and chance, wind speed, gusts and direction, sunrise and sunset, and night shading. Hover, tap or use the arrow keys for every detail of each hour.

### 3. Weather along a route
Enter a start and destination. The app gets the driving route, checks the forecast for each part of the road **at the time you will reach it**, and shows:
- a map colored by risk, and a weather and elevation profile along the route,
- rain, snow, ice, wind and fog for each stretch, with the road name and mile,
- the conditions when you arrive,
- the dangerous sections, and the **best time to leave** in the next 12 hours.

### 4. Compare up to four places
A 7-day side-by-side outlook, scored for what you plan to do: time outdoors, hiking, a beach or lake day, or snow sports. It names the winner and why, marks the best place each day, and charts scores, highs, lows, rain and sunshine.

### 5. Weather event simulator
- **What if the temperature drops 15 degrees?** Feels-like, humidity, fog and frost, and whether rain turns to snow, with an animated scene.
- **How much rain piles up in 12 hours?** Different rain patterns, or the real forecast, with a rain gauge and what each amount means on the ground.
- **How does wind chill change with wind speed?** The National Weather Service formula, with frostbite times.
- **When will snow turn to rain?** Uses the wet-bulb temperature, for a scenario or your real forecast.

## Controls

| Key | Action |
|---|---|
| `1` `2` `3` `4` | My day · Route · Compare · Simulator |
| `/` | Search for a place |
| `L` | Use my location |
| `U` | Switch °F / °C units |
| `R` | Refresh the forecast, alerts and radar |
| `P` | Play or pause the radar |
| `F` | Big radar on or off |
| `←` `→` | Move through the hours on the timeline |
| `?` | Help |
| `Esc` | Close help, the big radar or suggestions |

It works on desktop, tablet and phone. If your device has **Reduce motion** turned on, the animations stop.

## Data

- Forecasts and place search: [Open-Meteo](https://open-meteo.com/) (free, no key, CC BY 4.0)
- Air quality: the Copernicus CAMS model, through Open-Meteo. It is an estimate, so smoke close to you can be worse than shown.
- Official alerts: the US [National Weather Service](https://www.weather.gov/) (US only), checked every 5 minutes while the page is open. The page can't alert you when it is closed, so keep emergency alerts on in your phone.
- Radar: NWS NEXRAD through the [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/), and [RainViewer](https://www.rainviewer.com/)
- Driving routes: the public [OSRM](https://project-osrm.org/) server, with © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Map tiles: © OpenStreetMap contributors
- Place names for "Use my location": BigDataCloud

The places you type are sent to those services to get answers. Your places and settings are saved only in your browser. Impact ratings are estimates for planning, not official warnings; check your national weather service for warnings.

See also: [Weather](https://mikeiem.github.io/Weather/).

## License

[MIT](LICENSE)
