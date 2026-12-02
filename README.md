# Township Connect

**Never miss trash day in Jenkins Township.**
A small, phone-friendly web app that tells residents their trash and recycling day, which recycling goes out this week, and when holidays move pickup.

**Use it:** https://angevalenti.github.io/township-connect

<p>
  <img src="screenshots/lookup.png" alt="Typing a street name finds its pickup zone and day" width="280">
  <img src="screenshots/home.png" alt="Home screen showing the next pickup and what goes out" width="280">
</p>

---

## The problem

Jenkins Township mails every household a paper calendar each year. It goes on the fridge, and then it gets lost. Without it, residents have to remember:

- which of four pickup days their street is on (Tuesday to Friday)
- whether this week is **metal & plastic** or **cardboard & paper** recycling, which alternate weekly
- when a holiday pushes pickup to the next business day
- yard waste season, bulk item rules, and what can't be recycled at all

Our neighborhood group kept asking the same questions. This app answers them in one tap.

## What it does

- **Find your day by street.** Type your street (house numbers and shortcuts like "st" or "rd" are fine) and the app finds your zone. Or just tap your day.
- **Next pickup, front and center.** "Tomorrow" in big type, a reminder to put carts out the night before, and exactly what goes out.
- **Holiday changes.** If a holiday lands on your day, the app shows the moved date before it happens.
- **The full 2026 calendar**, colored like the paper one: green for metal & plastic, yellow for cardboard & paper, red for holidays.
- **What goes where.** Recycling rules, yard waste, bulk items and what never goes in the bin.
- **Works offline** and installs to the home screen like an app.

## Designed for every neighbor

Many of the people who need this most are older residents, so the design starts there.

| Decision | Why |
|---|---|
| **Atkinson Hyperlegible** for body text | A typeface designed by the Braille Institute for low-vision readers. Letters that are easy to confuse (I, l, 1) look clearly different. |
| **18px base text** and large headlines | Larger than most websites, readable without zooming. |
| **Big tap targets** | Day buttons and menu items are easy to hit with less steady hands. |
| **Color always comes with words** | Green and yellow are always labeled "Metal & Plastic" and "Cardboard & Paper," so color-blind residents aren't guessing. |
| **No account, no sign-up** | Pick your street or day once. The app remembers it on that phone. |
| **Plain language** | "Put your carts out tonight," not "Collection scheduled." |
| **A menu that never moves** | Four labeled tabs stay at the bottom of every screen. |
| **Familiar colors** | The green, yellow and red match the township's own paper calendar, so it feels like the thing residents already know. |

## How the schedule works

Everything lives in the `<script>` at the top of `index.html`, sourced from the township's **2026 Refuse & Recycling Calendar** and **Refuse & Recycling Zones** sheet:

- `HOLIDAYS`: dates the township is closed.
- `WEEK_ZERO`: recycling alternates weekly. The week of Monday, Dec 29, 2025 is metal & plastic, the next is cardboard & paper, and so on.
- `Z`: every street and its zone (A = Tuesday, B = Wednesday, C = Thursday, D = Friday).
- If a pickup lands on a holiday, it moves to the next business day, per the township calendar.

### Updating for a new year

1. Change `YEAR`.
2. Replace `HOLIDAYS` with the new calendar's red dates.
3. Check the first green week on the new calendar and set `WEEK_ZERO` to the Monday of that week.
4. In `sw.js`, change `VERSION` so phones pick up the new file.

## Add it to your phone

**iPhone:** Open the link in **Safari** → tap the **Share** button (square with an arrow) → **Add to Home Screen** → **Add**.

**Android:** Open the link in **Chrome** → tap the **three dots** → **Add to Home screen** (or **Install app**).

## Sharing it with neighbors

The app went out to the neighborhood through our community Slack group with a one-page flyer. Neighbors scan the QR code, type their street and add the app to their home screen in under a minute.

<img src="flyer/township-connect-flyer.png" alt="Flyer: Never miss trash day again, with a QR code and three steps to add the app" width="420">

Download: [flyer image (PNG)](flyer/township-connect-flyer.png) · [print version (PDF)](flyer/township-connect-flyer.pdf)

## Built with

Plain HTML, CSS and JavaScript in a single file. No frameworks, no tracking, no cookies, no data leaves the phone. Hosted free on GitHub Pages.

Design and direction by Angela Valenti. Built with help from Claude.

---

*Made by neighbors. This is not an official Jenkins Township app. When in doubt, call the township office at 570-654-3315 or visit [jenkinstownship.net](https://www.jenkinstownship.net/refusecollection).*
