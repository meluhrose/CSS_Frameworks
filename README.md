# CSS Frameworks Course Assignment

## Description

Bubbles is a responsive social media interface designed to provide a friendly and playful space for users to connect, share their thoughts and discover posts.

The goal of this assignment was to create a responsive front-end application using a CSS framework installed via npm. Tailwind CSS was used to create consistent styling, responsive layouts and reusable components.

The project was later improved as part of Portfolio 2, focusing on visual identity, responsiveness, accessibility and maintainable styling.

**Live website:** [Bubbles Social](https://meluhrose.github.io/CSS_Frameworks/)

<img width="625" height="625" alt="bubble homepage" src="https://github.com/user-attachments/assets/8cae7c38-f534-4933-b2b9-e8c68304dd9d" />
<img width="625" height="625" alt="feed layout" src="https://github.com/user-attachments/assets/1e079f14-c1b8-4198-a3cc-92c615920404" />


## 🛠 Built With

- HTML
- CSS
- Tailwind CSS
- npm (Node Package Manager)
- Prettier
- Google Font (Bagel Fat One & Roboto Condensed)

## Design and Styling

Bubbles was inspired by the soft, and playful appearance of bubbles. A lavender and pink colour palette, rounded components, subtle shadow and decorative bubbles create a welcoming and consistent appearance throughout the application. 

**Bagel Fat One** is used for headings and branding, while **Roboto Condensed** is used for body text and supporting content.

The bubbles is created by using CSS pseudo elements, radial gradients, transparency and shadow without requiring additional images of JavaScript. 

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm

### 1. Clone the repository

```bash
git clone https://github.com/meluhrose/CSS_Frameworks.git
cd CSS_Frameworkds
```
### 2. Install dependencies
```bash
   npm install
   ```
### 3. Start Tailwind CSS in watch mode

```bash
npm run dev
```
### 4. Run the application
Open index.html using a local development server, such as the Live Server extension in VSCode.

### 5. Build Production

```bash
npm run build
```


## 📃 Pages

### 1. Authentication Page (/index.html)

- Login Form
- Email validation
- Password with a minimum length of 8 characters
- Link to register page
- Successful login will be directed to profile page

### 2. Register Page (/register/index.html)

- Registration Form
- Username input
- Email input with validation
- Password input with minimum length of 8 characters
- Register button to create account
- Successfully registered will be directed to log in page

### 3. Feed Page (/feed/index.html)

- Search bar
- Sort options
- Create post form with option to post an image
- Lists of posts from user and followers
- Responsive feed layout

### 4. Profile Page (/profile/index.html)

- Profile Image and username
- Follow button
- Display of followers/following
- Users latests posts

## Portfolio 2 Improvements

As part of Portfolio 2, the original project was reviewed and improved based on the feedback given from the grading instructor. Now the application creates a more consistent, responsive and maintainable application.

### Visual Styling

- Introduced a bubble inspired lavendar and pink colour palette
- Created a decorative background using CSS pseudo elements and gradients
- Improved visual consistency through rounded cards, buttons, inputs, and images
- Established consistent typography and component styling

### Code Structure and Maintainability

- Centralized colours and typography using Tailwind theme vairables
- Created reusable styles for cards, forms, buttons, navigation, and avatars
- Reduced repetitive utility classes across all HTML pages
- Separated global styling, reusable components and page specific layout utilities

### Responsiveness

- Improved layouts using a mobile as the base
- Replaced restrictive fixed width elements with flexible containers
- Improved responsive navigation, form layouts and post grids
- Introduced responsive styling for decorative background elements

### Accessibility 

- Improved semantic HTML structure and heading hierarchy
- Added descriptive form labels and image alternative text
- Improved keyboard focus indicators
- Added active navigation states using "airi-current"


## Contact

🤍 Created by **Mila Cacho**

💌 Email: meluhrose@gmail.com
