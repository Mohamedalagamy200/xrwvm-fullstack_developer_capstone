# fullstack_developer_capstone

Full Stack Application Development Capstone Project - IBM Full Stack Software Developer Professional Certificate.

This project is a car dealerships review portal. Customers can explore car dealerships, filter them by state, view dealer reviews, and (after logging in) write reviews. It is built as a full-stack application with:

- Django - web application with static pages (Home, About Us, Contact Us), user management and dynamic pages
- Node.js/Express and MongoDB - backend services for dealerships and reviews
- Flask/NLTK sentiment analyzer - deployed on IBM Cloud Code Engine
- React - dynamic frontend pages
- Docker and Kubernetes - containerized deployment with CI/CD

## Repository structure

- `server/` - Django project (`djangoproj`, `djangoapp`), React frontend (`frontend/`) and the MongoDB/Express backend (`database/`)
- `server/frontend/static/` - static pages: `Home.html`, `About.html`, `Contact.html`
