# Ivan Angelov

**AI automation & software QA** · [Personal website](https://ivan-angelov.vankata034.chatgpt.site/)

I build web apps and test how they behave when the inputs change. My projects cover public transport, weather visualization and recurring payments. Each demo below opens in English and works without an account.

## Selected work

| Project | What to try | Under the hood |
| --- | --- | --- |
| [Sofia Travel](https://github.com/VankoFitt/Sofia-Travel) | [Plan a trip](https://sofia-travel.vankata034.chatgpt.site/en.html) and compare it with live vehicle positions. | GTFS, Web Workers, Leaflet |
| [ATMOS](https://github.com/VankoFitt/ATMOS) | [Rotate the globe](https://atmos-3d.vankata034.chatgpt.site/?lang=en) and switch between wind and pressure. | D3, Canvas, Open-Meteo |
| [SubTrack](https://github.com/VankoFitt/subtrack) | [Add a plan](https://subtrack.vankata034.chatgpt.site/?lang=en&demo=1) and check how the monthly total changes. | JavaScript, SQL, Node.js tests |

## A closer look at QA

In SubTrack, a renewal period can cross a month boundary, two accounts can hold similar subscriptions, and a reminder job can run twice. The [automated test suite](https://github.com/VankoFitt/subtrack/blob/main/subtrack-sites/tests/app.test.mjs) checks those cases alongside the calculations users see on screen.
