# 🍕 Pizza Store — Client

Frontend for a full-stack pizza ordering app. Customers can browse the menu, customize pizzas with extra options and place orders.

**Live demo:** [spring-pizza-store.netlify.app](https://spring-pizza-store.netlify.app/)  
**Backend repo:** [springboot-pizza-server](https://github.com/amontalvof/springboot-pizza-server) (Java + Spring Boot)

## Tech stack

- TypeScript
- React
- React Router DOM v6
- React Query (server state)
- Context API (client state)
- Formik + Yup (forms and validation)
- React Intl
- Styled Components
- Deployed on Netlify

## Features

- Menu with products fetched from the Spring Boot REST API
- Pizza customization with extra options
- Order form with validation
- Lazy-loaded routes for faster initial load
- Toast notifications and loading states

## Project structure

```
src
├── components   # Reusable UI components
├── constants
├── context      # Global state with Context API
├── helpers      # Fetch wrapper and utilities
├── hooks        # Custom hooks (React Query)
├── layout
├── pages
└── types
```

## Getting started

### Environment variables

Create a `.env` file in the project root:

```bash
REACT_APP_API_URL=http://localhost:8080
```

### Run

```bash
npm install
npm start
```

## Author

**Andy Montalvo** — [Portfolio](https://andymontalvowd-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/andy-montalvo-6a9a37148) · [GitHub](https://github.com/amontalvof)
