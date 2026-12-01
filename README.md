# Lifetime Countdown

A static page that counts down your remaining lifetime, computed from `birthdate` plus `lifeExpectancy` in `config.js`.
Pick the unit from the dropdown: years, months, days, hours, seconds, or milliseconds (default).

Served at https://countdown.jersondev.com (see `CNAME`).

## Open it

No build step, no dependencies. `index.html` loads `./config.js` as an ES module, so opening it via `file://` may not work. Use a local server:

```sh
python3 -m http.server
```

Then visit http://localhost:8000. To configure, edit `config.js`.
