# Responsive Navbar & Layout Project

This project demonstrates a **responsive navigation bar** with a hamburger menu for mobile screens and a simple three-box layout. It is built using **HTML, CSS, and JavaScript**.  

---

## Features

- **Responsive Navbar**
  - Shows a horizontal menu on desktop.
  - Collapses into a hamburger menu on screens smaller than 768px.
  - Toggle hamburger menu to show or hide navigation links.
  - Hamburger icon changes to a close icon when menu is open.

- **Three-Box Layout**
  - Simple three-box layout below the navbar.
  - Can be enhanced further with CSS Grid or Flexbox for responsiveness.

- **Styling**
  - Transparent navbar with adjustable opacity.
  - Background image for the page.
  - Modern button styles.

---

## Technologies Used

- **HTML5**
- **CSS3**
  - Flexbox
  - Media Queries
- **JavaScript**
  - DOM manipulation for hamburger toggle
- **Font Awesome**
  - For hamburger and close icons

---

## How It Works

1. **Navbar**
   - The navigation links are wrapped in a `.nav-links` container.
   - The hamburger icon (`.hamburger`) toggles the class `active` on the nav container.
   - When `.active` is applied, the navigation menu is displayed vertically.
   - The icon also toggles between `fa-bars` and `fa-xmark`.

2. **Boxes**
   - A container with three boxes (`.box1`, `.box2`, `.box3`) demonstrates a basic layout.
   - Can be styled further with Flexbox or CSS Grid for responsive layouts.

3. **Responsive Design**
   - Media queries at `max-width: 768px` adjust the layout for mobile screens.
   - Navbar switches from horizontal to vertical.
   - Hamburger menu is displayed only on smaller screens.

---

## How to Use

1. Clone the repository:

```bash
git clone <repository-url>
