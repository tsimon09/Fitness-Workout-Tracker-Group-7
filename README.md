# FitNut — Fitness and Nutrition Tracking Application

FitNut is a web-based fitness and nutrition tracking application designed to help users manage their health, establish healthier habits, and monitor their fitness progress through a centralized platform.

Developed as part of the Fall 2026 Software Engineering course at Georgia State University, FitNut combines fitness tracking, nutrition management, AI-assisted planning, instructional videos, and social networking into a single application.

## Live Application

**Website:** [https://fitnut.up.railway.app](https://fitnut.up.railway.app)

The application is deployed on Railway and can be accessed directly through a web browser. Users can create an account or log in to access the application's features.

## Project Overview

Managing personal health and fitness often requires multiple applications for tracking nutrition, physical activity, sleep, and personal goals. FitNut addresses this problem by bringing these capabilities together within one integrated platform.

The application is primarily designed for beginner and intermediate fitness users who want to develop healthier routines, monitor their progress, and receive personalized guidance without relying on several independent services.

FitNut emphasizes accessibility, personalization, usability, and consistency.

## Core Features

### User Management

- User registration and authentication.
- Secure password storage and session management.
- Account information and password management.
- Personalized user preferences.
- Role-based access for users and administrators.

### Summary Dashboard

- Daily, weekly, and monthly progress summaries.
- Calories consumed and calories burned.
- Activity and sleep duration.
- Nutritional breakdown and macronutrient visualization.
- Interactive charts and progress indicators.
- Fitness consistency tracking.
- Progress toward personal goals.

### Food Logging and Nutrition Tracking

- Food search using the USDA FoodData Central API.
- Manual food entry.
- Meal categorization and portion tracking.
- Calorie, protein, carbohydrate, fat, and fiber tracking.
- Food history and nutritional summaries.
- Editing and deletion of existing entries.

### Activity Tracking

- Logging of physical activities and workouts.
- Support for walking, running, cycling, swimming, strength training, and custom activities.
- Activity duration, intensity, distance, sets, and repetitions.
- Estimated calorie expenditure for supported activities.
- Activity history and weekly progress tracking.

### AI Meal Planner

- Personalized meal plan generation using Google Gemini.
- Meal suggestions based on user goals, dietary preferences, and calorie targets.
- Estimated nutritional information.
- Saved meal plans.
- Integration with recipe discovery.

### AI Workout Planner

- Personalized workout plan generation.
- Recommendations based on fitness level, goals, available equipment, and schedule.
- Structured workout routines with exercises, sets, and repetitions.
- Saved workout plans.

### AI Nutrition Recommendations

- Personalized food and nutrition suggestions.
- Recommendations informed by user preferences and fitness objectives.
- AI-assisted guidance for developing balanced eating habits.

### Ask Almond

Ask Almond is FitNut's integrated AI assistant, designed to provide conversational support for fitness, nutrition, and general wellness questions.

Users can interact with Almond directly through the application without leaving their current page.

### Exercise Video Library

- Searchable exercise demonstrations.
- Filtering by difficulty and muscle group.
- Embedded instructional videos.
- Written exercise instructions and form guidance.
- Video playback controls.
- Account-specific exercise favorites.

### Recipe Library

- Recipe discovery through TheMealDB.
- Search and category filtering.
- Recipes from a variety of international cuisines.
- Vegetarian, plant-based, seafood, and other meal options.
- Ingredient lists and preparation instructions.
- Cooking video demonstrations where available.
- Saved recipe collections.

### Sleep Tracking

- Recording of sleep and wake-up times.
- Automatic sleep duration calculations.
- Sleep quality ratings.
- Sleep history and progress summaries.

### Biometric Data Tracking

- Recording and updating personal body measurements.
- Tracking changes in biometric information.
- Integration with personalized fitness and nutrition features.

### Goal Setting

- Personalized fitness objectives.
- Daily calorie targets.
- Weekly activity targets.
- Progress monitoring through the dashboard.
- Ability to update goals as user needs change.

### Personal Record Tracking

- Tracking personal achievements using recorded activities.
- Identification of best recorded performances.
- Activity-specific performance summaries.
- Monitoring fitness improvements over time.

### Motivation and Reminders

- Customizable reminders for daily health and fitness activities.
- Meal, workout, hydration, and weigh-in reminders.
- Scheduled reminder processing.
- Motivational messages.
- In-app notifications with snooze and dismiss options.

### Social Networking

- User search and friend connections.
- Social activity feed.
- Sharing fitness updates and achievements.
- Post interactions through likes and comments.
- Community engagement and accountability.

### Administration

- Dedicated administrative interface.
- Registered user management.
- Account status management.
- Role-based access restrictions.

## Technology Stack

| Component | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| Template Engine | Jinja2 |
| Database | MySQL |
| Database Connectivity | MySQL Connector/Python |
| Artificial Intelligence | Google Gemini API |
| Nutrition Data | USDA FoodData Central API |
| Recipe Discovery | TheMealDB API |
| Video Demonstrations | YouTube |
| Production Web Server | Gunicorn |
| Deployment | Railway |
| Version Control | Git and GitHub |

## System Architecture

FitNut follows a layered web application architecture that separates the user interface, application logic, database operations, and external service integrations.

### Presentation Layer

The frontend provides the user interface through HTML, CSS, JavaScript, and Jinja2 templates. It displays user records, interactive charts, forms, AI-generated content, and multimedia resources.

### Application Layer

The Flask backend handles authentication, application routes, input validation, business logic, database operations, and communication with external APIs.

### Data Layer

MySQL provides persistent storage for user accounts, fitness records, nutrition logs, preferences, goals, social interactions, reminders, saved content, and AI-generated plans.

### External Services

FitNut integrates external services to support AI-generated recommendations, nutritional information, recipe discovery, and instructional video content.

```text
                   User / Web Browser
                           |
                           v
                Frontend and Templates
                HTML, CSS, JavaScript
                           |
                           v
                  Flask Application
                           |
             +-------------+-------------+
             |                           |
             v                           v
        MySQL Database             External Services
                                   - Google Gemini
                                   - USDA FoodData Central
                                   - TheMealDB
                                   - YouTube
```

## Database Integration

FitNut uses a relational MySQL database to manage application data and maintain relationships between users and their associated records.

The database supports the following functional areas:

| Functional Area | Stored Information |
| --- | --- |
| User Management | Accounts, sessions, preferences, and account roles |
| Nutrition | Meal records, food entries, meal categories, and measurement units |
| Activity Tracking | Activity types, workout records, and activity details |
| Sleep Tracking | Sleep records and quality ratings |
| Biometrics | Personal body measurements |
| Goals | Fitness objectives and progress targets |
| Reminders | Reminder schedules and notifications |
| Social Networking | Connections, posts, comments, and interactions |
| Recipe Library | Recipe information and saved recipes |
| Exercise Library | Saved exercise favorites |
| AI Features | Generated plans and recommendations |

User-submitted information is processed by the Flask backend and stored in the database. The application retrieves these records to populate tables, histories, summaries, charts, and other frontend components.

This allows users to create, retrieve, update, and delete supported records while maintaining persistent account-specific information.

## User Interface and Experience

FitNut's interface was designed to provide a consistent and accessible experience across its different features.

The application includes:

- Responsive page layouts.
- Light and dark appearance modes.
- Consistent navigation and page organization.
- Interactive dashboard visualizations.
- Progress rings and fitness consistency indicators.
- Searchable and filterable content libraries.
- Loading indicators and visual feedback.
- A dedicated visual identity for AI-assisted features.
- An integrated conversational AI assistant.

## Local Installation

### Prerequisites

Before running FitNut locally, ensure that the following are available:

- Python 3
- MySQL Server
- Git
- pip
- Google Gemini API key for AI functionality
- USDA FoodData Central API configuration for external food search

### 1. Clone the Repository

Clone this repository using GitHub's Code menu or download the source code.

Navigate to the application directory:

```bash
cd Fitness-Workout-Tracker-Group-7
cd FitNut
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Configure the application using the environment configuration provided in the repository.

The application requires database connection settings and API credentials for its external integrations.

Example configuration:

```env
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3307
MYSQL_USER=your_database_user
MYSQL_PASSWORD=your_database_password
MYSQL_DATABASE=fitnut

GEMINI_API_KEY=your_gemini_api_key
```

Use the appropriate database host, port, credentials, and AI model configuration for your environment.

Actual API keys, passwords, and other sensitive credentials should never be committed to version control.

### 5. Start and Initialize the Database

Ensure that MySQL is running before starting the application.

For the project's Windows-based local MySQL configuration:

```powershell
.\scripts\start-mysql.ps1
```

For a new database installation:

```bash
python scripts/init_database.py
```

Database initialization and schema upgrades must be performed using an account with the necessary database permissions.

Existing databases should be backed up before applying schema changes.

### 6. Run the Application

```bash
python app.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

### 7. Background Reminder Processing

To enable independent scheduled reminder processing, open a separate terminal and run:

```bash
python scripts/reminder_worker.py
```

The Flask application and reminder worker should remain running while testing scheduled reminders locally.

## Deployment

FitNut is deployed on Railway.

**Production URL:** [https://fitnut.up.railway.app](https://fitnut.up.railway.app)

The production environment uses a hosted application service and a configured MySQL database.

Deployment configuration includes:

- Production application hosting.
- Database connectivity.
- Environment-based configuration.
- Secure management of API credentials.
- Gunicorn application serving.
- HTTPS access.

The application can be updated through the project's GitHub repository and Railway deployment configuration.

## Testing and Validation

FitNut was developed and tested incrementally throughout multiple software engineering sprints.

Testing activities included:

- User registration and authentication.
- Form validation and invalid input handling.
- Food logging and nutritional calculations.
- Activity logging and calorie estimation.
- Database insertion and retrieval.
- Dashboard summaries and progress calculations.
- Exercise search and filtering.
- AI-generated meal and workout plans.
- Recipe discovery and video integration.
- Reminder scheduling and notification handling.
- User account management.
- Responsive interface behavior.

Testing focused on verifying individual features, identifying defects, and improving integration between application components.

## Development Process

The project followed an incremental, sprint-based software engineering development process.

Development activities included:

1. Problem identification and project planning.
2. Requirements elicitation and analysis.
3. Use case development.
4. Activity and sequence diagram modeling.
5. Database design and implementation.
6. Frontend and backend development.
7. External API integration.
8. Functional testing and defect resolution.
9. Architectural modeling.
10. Cloud deployment and final documentation.

Git and GitHub were used to manage source code, feature branches, bug fixes, pull requests, and integration between development contributions.

## Security and Privacy

FitNut incorporates application-level security practices to protect user accounts and associated records.

These include:

- Password hashing.
- Session-based authentication.
- Role-based authorization.
- Server-side input validation.
- Parameterized database queries.
- Environment-based credential management.
- Restricted application database permissions.
- Account-specific data access.

Sensitive configuration files, database credentials, and API keys should remain outside the public repository.

## Current Limitations

FitNut depends on external services for certain features.

- AI-generated content may vary in accuracy and availability.
- Nutritional information depends on available food database records.
- Recipe nutritional information may not be available for every recipe.
- Video availability and playback controls depend on the external video provider.
- Independent scheduled reminder processing requires an active background worker.
- Calorie expenditure calculations are estimates rather than clinical measurements.

FitNut is intended as a fitness and wellness tracking tool and does not replace professional medical, nutritional, or exercise guidance.

## Future Improvements

Potential areas for continued development include:

- Expanded nutritional information for recipes.
- Integration with wearable fitness devices.
- Additional exercise and recipe content.
- More advanced health and fitness analytics.
- Expanded notification delivery options.
- Enhanced automated testing.
- Continued accessibility and performance improvements.

## Project Team

**Group 7 — Software Engineering Project**

| Team Member |
| --- |
| Frank Eson |
| Priyansh Ratnala |
| Rebecca Royster |
| Tyler Simon |
| Hamza Yassin |

**Faculty Advisor:** Dr. Tushara Sadasivuni

**Institution:** Georgia State University

**Semester:** Fall 2026

## Acknowledgments

The development team acknowledges the guidance and feedback provided throughout the Software Engineering course, as well as the open-source technologies and external services that supported the implementation of FitNut.

## Disclaimer

FitNut was developed as an academic software engineering project. The application provides general fitness, nutrition, and wellness tracking functionality for educational and informational purposes.

AI-generated recommendations and estimated health metrics should not be interpreted as professional medical advice.

**FitNut | Group 7 | Georgia State University | Fall 2026**
