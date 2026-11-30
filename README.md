# Focker Gym

A responsive, animated multi-page website concept for Focker Gym, including a home page, class information, and a visit-request form.

## Pages

- `index.html` — gym overview, coaches, membership options, and visit information.
- `classes.html` — class descriptions and an example weekly schedule.
- `booking.html` — visit request form with client-side validation and confirmation.

## Preview locally

Open `index.html` in a browser, or run a local static server from the repository root:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080.

## Deploy with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then save.
4. After the Pages workflow finishes, the site should be available at `https://sonipiyush1.github.io/focker-gym/`.

## Before launch

- Replace the example class schedule, address, opening hours, contact email, and membership details with accurate gym information.
- The booking form currently confirms in the browser only; it does not transmit or store requests. Connect a form backend or service to receive bookings.
- Photos and fonts are loaded from external services and require an internet connection.
