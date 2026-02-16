# Student Info App

A Vue 3 application demonstrating component usage, props, state management, routing, and API integration.

## Features

### Part A - Project Setup ✅
- Vue 3 project with proper folder structure
- Organized components and pages directories
- Clean and maintainable code structure

### Part B - Components & Props ✅
- **HeaderComponent**: Navigation header with routing links
- **StudentComponent**: Displays individual student information
- Props passed: name, course, year, email
- State management for students list, loading, and error states
- Event handler button in StudentComponent

### Part C - Routing ✅
- Client-side routing with Vue Router
- Two pages:
  - **Home**: Landing page with features
  - **Students**: Student directory with API data
- Navigation links in header

### Part D - API Integration ✅
- Fetches data from JSONPlaceholder API
- Displays users as students with transformed data
- Loading state with spinner animation
- Error handling with retry functionality
- Proper error messages

### Part E - Code Quality ✅
- Clean, readable code with proper naming conventions
- Component-based architecture
- Responsive design
- No errors in implementation

## Project Structure

```
student-info-app/
├── src/
│   ├── components/
│   │   ├── HeaderComponent.vue
│   │   └── StudentComponent.vue
│   ├── pages/
│   │   ├── Home.vue
│   │   └── Students.vue
│   ├── router/
│   │   └── index.js
│   ├── App.vue
│   └── main.js
├── package.json
└── README.md
```

## Installation & Running

1. Navigate to project directory:
```bash
cd student-info-app
```

2. Install dependencies (already done):
```bash
npm install
```

3. Run development server:
```bash
npm run dev
```

4. Open browser and navigate to the URL shown in terminal (usually http://localhost:5173)

## Usage

- Navigate between Home and Students pages using the header links
- View student information fetched from the API
- Click "View Details" button on any student card to see an alert with their info
- If API fails, an error message will appear with a retry button

## Technologies Used

- Vue 3 (Composition API with Options API)
- Vue Router 4
- Fetch API for HTTP requests
- CSS3 for styling
