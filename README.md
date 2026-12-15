# CDS College Portal Demo

A small, public, static demonstration of a student and staff portal. The sample names, marks, and balances are fictional.

## Run locally

Open `index.html` in a browser. Use **View as student** or **View as staff** to explore. Staff can open **Publish results**, choose a demo student, enter marks, and publish them; switch to the student view and select that profile under **Results** to see the marks. Published results and notices are saved only in that browser's local storage.

## Important

This is a demo only. It has no real authentication, backend, payment processing, or secure student records. Do not enter real personal or financial information.

## Publish with GitHub Pages

For the first deployment, open the repository's **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow in `.github/workflows/pages.yml` will then publish this site on pushes to `main`.
