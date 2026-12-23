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
├── screenshots/       # Page screenshots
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

[ZOA Cafe](https://zoa-cafe.vercel.app)

## Screenshots

### Home
- **Mobile** ![Home - Mobile](screenshots/zoa-cafe-home-page-375px-screenshot.png)
- **Tablet** ![Home - Tablet](screenshots/zoa-cafe-home-page-768px-screenshot.png)
- **Desktop** ![Home - Desktop](screenshots/zoa-cafe-home-page-1280px-screenshot.png)
- **Large Desktop** ![Home - Large Desktop](screenshots/zoa-cafe-home-page-1440px-screenshot.png)
### Menu
- **Mobile** ![Menu - Mobile](screenshots/zoa-cafe-menu-page-375px-screenshot.png)
- **Tablet** ![Menu - Tablet](screenshots/zoa-cafe-menu-page-768px-screenshot.png)
- **Desktop** ![Menu - Desktop](screenshots/zoa-cafe-menu-page-1280px-screenshot.png)
- **Large Desktop** ![Menu - Large Desktop](screenshots/zoa-cafe-menu-page-1440px-screenshot.png)
### Gallery
- **Mobile** ![Gallery - Mobile](screenshots/zoa-cafe-gallery-page-375px-screenshot.png)
- **Tablet** ![Gallery - Tablet](screenshots/zoa-cafe-gallery-page-768px-screenshot.png)
- **Desktop** ![Gallery - Desktop](screenshots/zoa-cafe-gallery-page-1280px-screenshot.png)
- **Large Desktop** ![Gallery - Large Desktop](screenshots/zoa-cafe-gallery-page-1440px-screenshot.png)
### Contact
- **Mobile** ![Contact - Mobile](screenshots/zoa-cafe-contact-page-375px-screenshot.png)
- **Tablet** ![Contact - Tablet](screenshots/zoa-cafe-contact-page-768px-screenshot.png)
- **Desktop** ![Contact - Desktop](screenshots/zoa-cafe-contact-page-1280px-screenshot.png)
- **Large Desktop** ![Contact - Large Desktop](screenshots/zoa-cafe-contact-page-1440px-screenshot.png)
