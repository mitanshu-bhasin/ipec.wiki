1. Introduction
IPEC Expense Manager is a high-performance, enterprise-grade web application designed for seamless expense tracking and employee management. Built with a modular architecture, it ensures scalability and security.

2. Tech Stack
Frontend: HTML5, CSS3 (Enterprise UI), JavaScript (ES6+)

Backend/Database: Firebase Firestore & Authentication

Hosting: Netlify with Continuous Deployment (CD)

Optimization: Gzip/Brotli compression and Auto-minification

3. Folder Structure
After the v1.0.0 refactor, the project follows a clean directory layout:

/css: Global and component-specific styles

/js: Logic files including firebase-config.js and admin-logic.js

/components: Extracted HTML modules like Navbar and Sidebar

_redirects & netlify.toml: Deployment and routing configurations

4. Security Features
Environment Protection: Access to env.js and firestore.rules is restricted via Netlify redirects.

Headers: Implemented X-Frame-Options and CSP for protection against clickjacking and XSS.

5. How to Deploy
Clone the repository: git clone https://github.com/mitanshu-bhasin/ipec.git

Connect your Firebase project in js/firebase-config.js.

Push to GitHub and link with Netlify for auto-deployment.