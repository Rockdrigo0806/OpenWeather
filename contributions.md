# Contributing to OpenWeather

Thank you for your interest in contributing to **OpenWeather**! Contributions of all sizes—from bug fixes and styling to documentation improvements—are welcome.

## Ways to Contribute

- **Report bugs:** Open an issue describing what happened, what you expected, and steps to reproduce it.
- **Suggest features:** Ideas like weather icons, °C/°F toggle, search history, or responsive design are welcome.
- **Improve the UI:** Help style the app using `style.css` and link it in `index.html`.
- **Improve reliability:** Add error handling for invalid/empty city names, URL encoding for city names with spaces, or fix unit labels (e.g., OpenWeatherMap returns pressure in `hPa`).
- **Improve docs:** Fix typos or make setup instructions clearer.

## How to Submit a Contribution

1. **Fork** the repository on GitHub:
   `https://github.com/divyansh1575/OpenWeather`

2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/OpenWeather.git
   cd OpenWeather
   ```

3. **Create a new branch** for your change:
   ```bash
   git checkout -b fix/your-change-name
   ```

4. **Make your changes** and test them by opening `index.html` in your browser.
   - Use your own local OpenWeatherMap API key while testing.
   - Make sure to replace it back with `"Your-API-Key-Here"` before committing.

5. **Commit** your changes with a clear message:
   ```bash
   git add index.html script.js style.css
   git commit -m "Describe your change clearly"
   ```

6. **Push** your branch to your fork:
   ```bash
   git push origin fix/your-change-name
   ```

7. **Open a Pull Request** against the `main` branch of `divyansh1575/OpenWeather`.

## Contribution Guidelines

- **Never commit secrets:** Do not commit real API keys or `.env` files.
- **Keep it simple:** This project uses plain HTML, CSS, and vanilla JavaScript—please avoid adding heavy frameworks or unnecessary dependencies unless discussed first.
- **One change per PR:** Keep pull requests focused and easy to review.
- **Explain your change:** Include a short summary of what you changed and how you tested it in your PR description.

## Pull Request Checklist

- [ ] No real API keys or `.env` files are included in the commit.
- [ ] Tested in the browser with at least one valid city (e.g., `Hyderabad` or `London`).
- [ ] Changes are focused, readable, and match the existing project style.
- [ ] `README.md` is updated if setup or behavior changed.
