<p align="center">
  <img src="assets/logo.svg" width="112" alt="Moneta logo">
</p>

<h1 align="center">Moneta</h1>
<p align="center"><strong>Grow what you earn.</strong><br>
A friendly personal finance app for anyone, anywhere. It runs entirely in your browser.</p>
<p align="center"><a href="https://iftakhan.github.io/Moneta/"><strong>Open the live app →</strong></a></p>

<p align="center">
  <img src="assets/screenshot-dark.jpg" width="49%" alt="Moneta overview in dark mode">
  <img src="assets/screenshot-light.jpg" width="49%" alt="Moneta overview in light mode">
</p>

## What it does

- **Track spending.** Log expenses and income in seconds with the quick-add button, or just type "spent 450 on rickshaw" to the advisor.
- **Works in any country.** Pick your country and Moneta builds an investment plan for you: how much to keep as an emergency fund and how to split the rest between safe savings, fixed deposits, stocks and gold. The split is based on your age, risk comfort, time horizon and any debt, with projections of what your money could grow to.
  - **Detailed local plans** for Bangladesh, India, Pakistan, the United Arab Emirates, the United Kingdom and the United States, using real local options (for example Sanchayapatra, FDR and DPS in Bangladesh, PPF in India, ISAs in the UK and 401(k)s in the US), local currency and local tax tips.
  - **Everywhere else** gets a general plan built from globally available options such as savings accounts, bonds, index funds and gold, so anyone can use it.
- **Talk to the advisor.** A step-by-step guide that sets up your profile, logs spending, builds goals, runs a risk quiz and teaches short money lessons.
- **Make it a habit.** Earn XP, grow a money plant, keep a streak, unlock badges, take on weekly challenges and fill goal jars.
- **Light, dark or auto.** A clean, flat design with one orange accent, on desktop and phone.

## Your data stays with you

Moneta has no server and no account. Everything you enter is saved in your browser's local storage on your own device, and nothing is collected or sent anywhere. Clearing your browser data removes it, so use **Export backup** in **Profile & data** to keep a copy.

The only outside requests load the Inter font from Google Fonts and the Chart.js library from cdnjs. They see an ordinary web request but none of your data.

## Run it

It's a single file, with no build step.

```bash
git clone https://github.com/Iftakhan/Moneta.git
cd Moneta
open index.html        # or double-click it
```

### Publish with GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

Your app will be live at `https://iftakhan.github.io/Moneta/`.

## Project structure

```
Moneta/
├── index.html      # the whole app: markup, styles and script
├── assets/         # logo and screenshots for this README
├── LICENSE
└── README.md
```

## Disclaimer

Moneta is for learning and planning. It is not licensed financial advice. Rates and returns are estimates, so check current figures with your bank or a licensed advisor before investing.

## Credits

Designed and built by [Ifta Khan](https://www.linkedin.com/in/md-iftakharul-islam-9069a7156/).
Charts by [Chart.js](https://www.chartjs.org/).

## License

[MIT](LICENSE)
