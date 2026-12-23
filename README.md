# ZOA Cafe

A responsive, multi-page website for ZOA Cafe in Jodhpur, built with HTML5, CSS3, and Tailwind CSS.

## About the Project

ZOA Cafe is a local cafe business website. It showcases the cafe, its menu, photos and videos, and contact information for visitors.

## Website Pages

- **Home (`index.html`)** - Introduction, highlights, testimonials, and cafe information.
- **Menu (`menu.html`)** - Food and beverages with pricing.
- **Gallery (`gallery.html`)** - Cafe photos and videos.
- **Contact (`contact.html`)** - Contact form, cafe address, location, and business hours.

## Technologies Used

- HTML5
- CSS3
- Tailwind CSS v4.3.5
- Google Fonts - Cormorant Garamond and DM Sans
- Font Awesome 6.7.2 - Icons
- JavaScript - Not used

## Project Structure

```text
ZOA_Cafe/
├── assets/              # Images and videos
├── src/
│   ├── input.css        # Tailwind CSS source
│   └── output.css       # Generated stylesheet used by the pages
├── contact.html
├── gallery.html
├── index.html
├── menu.html
├── .gitignore
├── package-lock.json
├── package.json
└── README.md
```

## Run Locally

1. Clone or download the repository.
2. Open the project folder in VS Code.
3. Install the project dependencies:

   ```bash
   npm install
   ```

4. Start the Tailwind CSS watcher:

   ```bash
   npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
   ```

5. Open `index.html` in a browser.

## Live Website

[Add Vercel live website link after deployment]

## Screenshots

- Home: _Add the Home page screenshot here._
- Menu: _Add the Menu page screenshot here._
- Gallery: _Add the Gallery page screenshot here._
- Contact: _Add the Contact page screenshot here._
