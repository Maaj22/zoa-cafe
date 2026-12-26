# ZOA Cafe

A responsive, multi-page website for ZOA Cafe in Jodhpur, built with HTML5, CSS3, and Tailwind CSS.

## About the Project

ZOA Cafe is a local cafe business website. It showcases the cafe, its menu, photos and videos, and contact information for visitors.

## Website Pages

- **Home (`index.html`)** - Introduction, highlights, testimonials, and cafe information.
- **Menu (`menu.html`)** - Food and beverages with pricing.
- **Gallery (`gallery.html`)** - Cafe photos and videos.
- **Contact (`contact.html`)** - Contact form, cafe address, location, and business hours.

## Key Features

- Responsive design for mobile, tablet, and desktop screens.
- Mobile navigation menu built using HTML `<details>` and `<summary>` elements without JavaScript.
- Interactive hover effects and smooth animations.
- Floating WhatsApp and Instagram social media icons.

## Technologies Used

- HTML5
- CSS3
- Tailwind CSS v4.3.5
- Google Fonts - Cormorant Garamond and DM Sans
- Font Awesome 6.7.2 - Icons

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

## Connect With Me

- LinkedIn: [Maaj](https://www.linkedin.com/in/maaj-2a85092a2/)
- GitHub: [Maaj22](https://github.com/Maaj22)

## Screenshots

<h3 align="center">Mobile</h3>

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Home Page</strong></p>
      <img src="screenshots/zoa-cafe-home-page-375px-screenshot.png" alt="Home Page - Mobile screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Menu Page</strong></p>
      <img src="screenshots/zoa-cafe-menu-page-375px-screenshot.png" alt="Menu Page - Mobile screenshot" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Gallery Page</strong></p>
      <img src="screenshots/zoa-cafe-gallery-page-375px-screenshot.png" alt="Gallery Page - Mobile screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Contact Page</strong></p>
      <img src="screenshots/zoa-cafe-contact-page-375px-screenshot.png" alt="Contact Page - Mobile screenshot" width="100%">
    </td>
  </tr>
</table>

<h3 align="center">Tablet</h3>

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Home Page</strong></p>
      <img src="screenshots/zoa-cafe-home-page-768px-screenshot.png" alt="Home Page - Tablet screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Menu Page</strong></p>
      <img src="screenshots/zoa-cafe-menu-page-768px-screenshot.png" alt="Menu Page - Tablet screenshot" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Gallery Page</strong></p>
      <img src="screenshots/zoa-cafe-gallery-page-768px-screenshot.png" alt="Gallery Page - Tablet screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Contact Page</strong></p>
      <img src="screenshots/zoa-cafe-contact-page-768px-screenshot.png" alt="Contact Page - Tablet screenshot" width="100%">
    </td>
  </tr>
</table>

<h3 align="center">Desktop</h3>

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Home Page</strong></p>
      <img src="screenshots/zoa-cafe-home-page-1280px-screenshot.png" alt="Home Page - Desktop screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Menu Page</strong></p>
      <img src="screenshots/zoa-cafe-menu-page-1280px-screenshot.png" alt="Menu Page - Desktop screenshot" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Gallery Page</strong></p>
      <img src="screenshots/zoa-cafe-gallery-page-1280px-screenshot.png" alt="Gallery Page - Desktop screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Contact Page</strong></p>
      <img src="screenshots/zoa-cafe-contact-page-1280px-screenshot.png" alt="Contact Page - Desktop screenshot" width="100%">
    </td>
  </tr>
</table>

<h3 align="center">Large Desktop</h3>

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Home Page</strong></p>
      <img src="screenshots/zoa-cafe-home-page-1440px-screenshot.png" alt="Home Page - Large Desktop screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Menu Page</strong></p>
      <img src="screenshots/zoa-cafe-menu-page-1440px-screenshot.png" alt="Menu Page - Large Desktop screenshot" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Gallery Page</strong></p>
      <img src="screenshots/zoa-cafe-gallery-page-1440px-screenshot.png" alt="Gallery Page - Large Desktop screenshot" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <p align="center"><strong>Contact Page</strong></p>
      <img src="screenshots/zoa-cafe-contact-page-1440px-screenshot.png" alt="Contact Page - Large Desktop screenshot" width="100%">
    </td>
  </tr>
</table>
