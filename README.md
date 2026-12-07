# Silver Oaks Fixed Assets (demo)

A single-page public demo of **Silver Oaks Fixed Assets**, with example data only. It runs entirely in the browser. There is no build step, server or database.

The page is `index.html` at the repository root.

## Hosting

Publish this repository as a static site (for example a Render Static Site):

- no build command
- publish directory set to the folder that contains `index.html` (the repository root)

## Local preview

From the repository root:

```bash
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/

## Demo sign-in

The login screen lists the example PINs:

- Demo Manager — 1234 (full access)
- Demo Staff — 1111 (assets, moves, verification)
- Demo Viewer — 2222 (read, print and export)

Changes stay in this browser on that device. Use **Reset demo** to restore the example data.
