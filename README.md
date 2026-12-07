# Wayne Sports League Management System

## 1. Project Overview

**Wayne Sports League** is a web-based sports league management system developed using Python and Flask. It provides a centralized platform for managing sports clubs, players, fixtures, match results, league standings, news and administrative reports.

The application supports five sports:

- Football
- Basketball
- Cricket
- Volleyball
- Pickleball

The system provides three levels of access:

- **Public visitors:** Can browse league information without creating an account or logging in.
- **Registered members:** Can create an account, sign in and access the public website as authenticated members.
- **Administrators:** Can securely log in to manage clubs, players, matches, news and match reports.

The application uses SQLite for persistent data storage and follows a modular structure that separates web routes, business logic, database operations, data models and software design patterns.

## 2. Main Objectives

The main objectives of the project are to:

1. Provide an accessible online platform for displaying sports league information.
2. Support multiple sports within one league management system.
3. Maintain records of participating clubs and their players.
4. Manage match fixtures, venues, schedules and results.
5. Calculate league standings separately for each sport.
6. Allow administrators to publish and manage league news.
7. Provide a reporting facility for recording and tracking match-related reports.
8. Support public member registration and authentication.
9. Protect administrative functions through authentication and authorization.
10. Apply appropriate software engineering principles and object-oriented design patterns.
11. Provide automated tests to verify application functionality and reliability.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.15.2 | Main programming language |
| Flask 3.x | Web application framework |
| SQLite | Relational database |
| HTML5 | Page structure |
| CSS3 | Website styling |
| Jinja2 | Server-side HTML templating |
| pytest | Automated testing |
| pytest-cov | Test coverage measurement |
| Ruff | Python code quality and linting |
| Werkzeug | Password hashing and security utilities |

## 4. System Features

### 4.1 Public Website

Visitors can access the website without registering or logging in.

Public functionality includes:

- Homepage displaying league information and highlights.
- Club directory.
- Individual club details.
- Player directory.
- Individual player profiles.
- Match fixtures and results.
- Sport-specific league standings.
- Published league news.
- Health-check endpoint.

### 4.2 Multi-Sport Support

The system supports five sports:

| Sport | Number of Clubs |
|---|---:|
| Football | 9 |
| Basketball | 3 |
| Cricket | 3 |
| Volleyball | 3 |
| Pickleball | 3 |
| **Total** | **21** |

Each club is associated with a specific sport.

The multi-sport functionality includes:

- Assigning a sport when creating a club.
- Associating players with their respective clubs.
- Identifying the sport associated with each match.
- Preventing matches between clubs belonging to different sports.
- Filtering league standings by sport.
- Maintaining separate standings for each sport.

The project uses fictional clubs and prepared club logo images from the Pitchside database.

### 4.3 Club Management

Administrators can:

- Register new clubs.
- Edit existing club information.
- Delete clubs.
- Upload club logos.
- Assign clubs to supported sports.

Club information includes:

- Club name.
- Sport.
- City.
- Home stadium.
- Year founded.
- Club colours.
- Club logo.

Each club has its own logo. Players do not require individual profile images.

### 4.4 Player Management

Administrators can:

- Register players.
- Assign players to clubs.
- Edit player details.
- Delete player records.
- Record player positions.
- Maintain jersey numbers.
- Record nationality.
- Update player statistics.

Player information is associated with the relevant club and sport.

### 4.5 Match Management

Administrators can:

- Schedule new matches.
- Select home and away clubs.
- Specify match dates and times.
- Enter match venues.
- Edit match information.
- Record match results.
- Delete matches.

The system validates match information and prevents a club from playing against itself. Matches must also involve clubs participating in the same sport.

### 4.6 League Standings

The standings page calculates club performance from completed match results.

The standings include:

- Position.
- Club.
- Matches played.
- Wins.
- Draws.
- Losses.
- Goals scored.
- Goals conceded.
- Goal difference.
- Points.

Users can select a sport to view its standings independently.

For football, the standard scoring system is used:

- Win: 3 points.
- Draw: 1 point.
- Loss: 0 points.

For other sports, the current implementation provides basic win, draw and loss standings using provisional 3-point win and 1-point draw scoring. These points are intended as a simple project-wide standings mechanism and should not be interpreted as the official scoring rules of every sport.

### 4.7 News Management

Administrators can:

- Publish league news.
- View published articles.
- Delete news articles.

Visitors and registered members can read published news without administrator access.

### 4.8 Match Reports

The reporting functionality allows administrators to:

- Submit match-related reports.
- View submitted reports.
- Categorize reports.
- Update report statuses.
- Delete reports.

Available report statuses include:

- Pending.
- Reviewed.
- Resolved.

Report management is restricted to administrators.

### 4.9 Member Registration and Authentication

The application supports public member registration.

Visitors can:

- Create an account using their full name, email address and password.
- Confirm their password during registration.
- Sign in using their registered email address and password.
- Log out of their member account.

Registration includes:

- Required-field validation.
- Email format validation.
- Duplicate email checking.
- Password length validation.
- Password confirmation.
- Secure password hashing.

A newly registered member is automatically signed in.

Member accounts are assigned the `user` role by the application. Visitors cannot assign themselves administrator privileges through the registration form.

### 4.10 Administrator Authentication and Access Control

Administrator authentication is separate from member authentication.

Administrators can sign in through the administrator login page.

Security and access-control features include:

- Username and password authentication.
- Password hashing.
- Session-based authentication.
- Protected administrative routes.
- Role-based access control.
- Administrator logout.
- Restrictions preventing ordinary members from accessing administrator functions.

Only administrators can manage clubs, players, matches, news and reports.

## 5. Design Patterns

The application implements three software design patterns.

### 5.1 Memento Pattern

**Implementation:** `wayne_league/patterns/memento.py`

The Memento pattern supports saving and restoring previous report states.

The implementation contains:

- `ReportMemento`: Stores an immutable report snapshot.
- `ReportOriginator`: Maintains report state and creates or restores snapshots.
- `EditHistory`: Maintains bounded undo and redo histories.

The pattern supports:

- Saving report snapshots.
- Restoring previous report states.
- Undo operations.
- Redo operations.
- Limiting the number of stored snapshots.
- Clearing redo history when a new checkpoint is created.

### 5.2 Observer Pattern

**Implementation:** `wayne_league/patterns/observer.py`

The Observer pattern provides an event notification mechanism.

The implementation contains:

- `Observer`: Defines the notification interface.
- `EventPublisher`: Manages subscribers and publishes events.
- `AdminNotificationObserver`: Receives and stores notifications.

The pattern supports:

- Observer subscription.
- Observer unsubscription.
- Prevention of duplicate subscriptions.
- Publishing events to multiple observers.
- Storing received notifications.

### 5.3 Strategy Pattern

**Implementation:** `wayne_league/patterns/strategy.py`

The Strategy pattern provides interchangeable report-export methods.

The implementation contains:

- `ExportStrategy`: Defines the export interface.
- `CSVExportStrategy`: Exports records as CSV.
- `JSONExportStrategy`: Exports records as JSON.
- `ExportContext`: Executes the selected export strategy.

The pattern supports switching between CSV and JSON export implementations without changing the export context.

## 6. Project Structure

The project follows a modular Flask application structure.

```text
wayne_league/
│
├── wayne_league/
│   ├── __init__.py
│   ├── web.py
│   ├── repositories.py
│   ├── services.py
│   ├── models.py
│   │
│   └── patterns/
│       ├── __init__.py
│       ├── memento.py
│       ├── observer.py
│       └── strategy.py
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── teams.html
│   ├── team_detail.html
│   ├── players.html
│   ├── player_detail.html
│   ├── matches.html
│   ├── match_form.html
│   ├── standings.html
│   ├── news.html
│   ├── reports.html
│   ├── login.html
│   ├── register.html
│   ├── member_login.html
│   ├── dashboard.html
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│       └── teams/
│           ├── ann-arbor-athletic.png
│           ├── battle-creek-storm.png
│           ├── capital-city-cricket-xi.png
│           ├── detroit-dinkers.png
│           ├── flint-forge-basketball.png
│           ├── grand-rapids-paddle-club.png
│           ├── great-lakes-strikers.png
│           ├── harbor-united.png
│           ├── lakeshore-cricket-club.png
│           ├── lansing-pickleball-collective.png
│           ├── mackinac-volley-club.png
│           ├── motor-city-hoops.png
│           ├── northgate-rovers.png
│           ├── riverside-fc.png
│           ├── saginaw-spikers.png
│           ├── summit-city.png
│           ├── traverse-city-rangers.png
│           ├── valley-athletic.png
│           └── ...
│
├── tests/
│   ├── conftest.py
│   ├── test_management.py
│   ├── test_models.py
│   ├── test_news_reports.py
│   ├── test_patterns.py
│   ├── test_public_auth.py
│   └── test_repositories.py
│
├── instance/
│   └── wayne_league.sqlite3
│
├── requirements.txt
├── pyproject.toml
└── README.md
```

**Note:** This is a representative project structure. Some files and directories may differ in the working version.

## 7. Installation and Setup

### 7.1 Prerequisites

Ensure the following software is installed:

- Python 3.11 or later.
- pip.
- Windows Command Prompt or PowerShell.
- A web browser.

The project was developed using Python 3.15.2 on Windows.

### 7.2 Open the Project Directory

Open Command Prompt and navigate to the project directory:

```cmd
cd C:\work\wayne_league
```

### 7.3 Create a Virtual Environment

```cmd
python -m venv .venv
```

### 7.4 Activate the Virtual Environment

For Windows Command Prompt:

```cmd
.venv\Scripts\activate
```

After activation, the terminal should display something similar to:

```text
(.venv) C:\work\wayne_league>
```

### 7.5 Install Dependencies

Upgrade pip:

```cmd
python -m pip install --upgrade pip
```

Install the project dependencies:

```cmd
pip install -r requirements.txt
```

The main dependencies include:

```text
Flask
pytest
pytest-cov
ruff
```

### 7.6 Configure Administrator Credentials

The application supports environment variables for the initial administrator account.

For Windows Command Prompt:

```cmd
set WAYNE_ADMIN_USERNAME=admin
set WAYNE_ADMIN_PASSWORD=YourSecurePassword123!
```

Replace the example password with a strong password.

These commands apply to the current Command Prompt session. Configure persistent environment variables separately if required.

The initial administrator account is created during database initialization when it does not already exist.

**Important:** Changing the environment variables does not automatically change the password of an administrator account that already exists in the database.

### 7.7 Initialize the Database

The application initializes its SQLite database through its startup process.

Initialization creates the required tables and runs the configured database migrations and initial data seeding.

The database includes records for:

- Administrator and member accounts.
- Clubs and their associated sports.
- Players.
- Matches.
- Match reports.
- News articles.
- Application migrations.

The application includes migration support for the original Pitchside clubs and players and the additional multi-sport clubs.

**Important:** Do not delete the existing SQLite database when starting the application if you want to preserve existing league records, accounts and other stored information.

## 8. Running the Application

After activating the virtual environment and installing dependencies, start the application:

```cmd
python -m flask --app wayne_league.web run --debug
```

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

To stop the development server, press:

```text
CTRL + C
```

**Development server warning:** Flask's built-in development server is intended for development and testing. Use a suitable production WSGI server and secure deployment configuration before deploying the application publicly.

## 9. User Access and Navigation

### 9.1 Public Access

Visitors can browse the website without creating an account.

Main public pages include:

- Home.
- Clubs.
- Players.
- Matches.
- Standings.
- News.

### 9.2 Member Registration

Navigate to:

```text
http://127.0.0.1:5000/register
```

Complete the registration form with:

- Full name.
- Email address.
- Password.
- Password confirmation.

After successful registration, the member is automatically signed in and redirected to the homepage.

### 9.3 Member Login

Navigate to:

```text
http://127.0.0.1:5000/member/login
```

Sign in using the email address and password registered with the application.

Members can log out using the member logout option in the navigation.

### 9.4 Administrator Login

Navigate to:

```text
http://127.0.0.1:5000/login
```

Enter the administrator username and password configured during initial database setup.

After successful authentication, the administrator can access the management dashboard.

The dashboard provides access to administrative functions for:

- Clubs.
- Players.
- Matches.
- News.
- Reports.

The administrator must use the administrator logout option to end the session.

Member accounts cannot access administrator management pages.

## 10. Database Design

The application uses SQLite as its relational database management system.

The main database tables include:

| Table | Description |
|---|---|
| `users` | Stores administrator and member account records |
| `teams` | Stores club information, including sport |
| `players` | Stores player information and club associations |
| `matches` | Stores fixtures, venues, scores and match status |
| `match_reports` | Stores administrative match reports |
| `news` | Stores league news articles |
| `app_migrations` | Tracks completed database migrations |

### Database Relationships

- A club can have multiple players.
- Each player belongs to a club.
- Each club is associated with one supported sport.
- A match references a home club and an away club.
- Both clubs in a match must belong to the same sport.
- A match report records the user who created it.
- User and report relationships are maintained through database foreign keys where configured.

Database constraints help maintain data integrity, including restrictions against duplicate player jersey numbers within the same club, negative scores and matches involving the same club.

## 11. Automated Testing

The project uses pytest for automated testing.

The tests cover the main application components:

| Test file | Testing responsibility |
|---|---|
| `test_management.py` | Club, player and match management |
| `test_models.py` | Application data models |
| `test_news_reports.py` | News and report management |
| `test_patterns.py` | Memento, Observer and Strategy patterns |
| `test_public_auth.py` | Public routes, member registration and authentication, and administrator authentication |
| `test_repositories.py` | Database operations and repository functions |
| `conftest.py` | Shared test fixtures and configuration |

### 11.1 Run All Tests

```cmd
pytest -v
```

### 11.2 Generate a Coverage Report

```cmd
pytest --cov=wayne_league --cov-report=term-missing
```

### 11.3 Check Code Quality

```cmd
ruff check wayne_league tests
```

### 11.4 Compile Python Files

```cmd
python -m compileall wayne_league tests
```

### 11.5 Testing Results

The project has previously passed its automated test suite with more than 100 tests and achieved over 80% code coverage.

The test suite has since been extended with multi-sport and member authentication functionality. Therefore, the exact current test count and coverage should be obtained by running the commands above against the final project version.

The configured minimum coverage requirement is 80%.

## 12. Security Considerations

The application incorporates several security measures:

1. Passwords are stored as secure password hashes rather than plain-text passwords.
2. Administrator routes require authentication.
3. Role-based access control restricts administrative operations.
4. Public members cannot access protected management pages.
5. Database queries use parameterized SQL statements.
6. SQLite foreign-key constraints help maintain relational integrity.
7. Session-based authentication controls access to protected functionality.
8. Public registration assigns the ordinary member role on the server rather than trusting a submitted role.
9. Registration checks for duplicate email addresses and validates passwords.

### Additional Production Recommendations

Before public deployment:

- Use a strong, randomly generated Flask secret key.
- Configure secure session cookies.
- Enable HTTPS.
- Use a production WSGI server.
- Store administrator credentials securely.
- Add CSRF protection to state-changing forms.
- Add login and registration rate limiting.
- Consider email verification for new member accounts.
- Validate uploaded image files and impose upload-size limits.
- Back up the SQLite database regularly.
- Avoid committing secrets, production databases or virtual environments to public repositories.

## 13. Troubleshooting

### Problem: Python is not recognized

Check whether Python is installed:

```cmd
python --version
```

If necessary, install Python and enable the option to add it to PATH.

### Problem: Flask module not found

Activate the virtual environment:

```cmd
.venv\Scripts\activate
```

Then reinstall the dependencies:

```cmd
pip install -r requirements.txt
```

### Problem: Port 5000 is already in use

Start Flask on another port:

```cmd
python -m flask --app wayne_league.web run --debug --port 5001
```

Then visit:

```text
http://127.0.0.1:5001
```

### Problem: Administrator login fails

Check that:

- The correct administrator username is being used.
- The correct password is being entered.
- The database has been initialized.
- The administrator account exists in the database.

Remember that changing administrator environment variables does not change an existing account's password.

### Problem: Member login fails

Check that:

- The member account has been registered successfully.
- The correct registered email address is being used.
- The correct password is being entered.
- The account exists in the database.

Administrator credentials must be used on the administrator login page rather than the member login page.

### Problem: Club logos are not displayed

Check that the logo files are in the configured team image directory:

```text
static/images/teams/
```

Also verify that the filenames stored in the database match the actual image filenames.

### Problem: Tests fail because of missing dependencies

Run:

```cmd
pip install -r requirements.txt
```

Then execute:

```cmd
pytest -v
```

## 14. Future Improvements

Potential future enhancements include:

- Sport-specific player statistics.
- Advanced match and player search.
- CSV and JSON report downloads integrated into the administrative interface.
- Email notifications for administrators.
- Improved reporting and audit history.
- Sport-specific competition rules and scoring systems.
- User-facing match notifications.
- Email verification and password recovery.
- Deployment to a production hosting environment.
- Database backup and restoration tools.

The Memento, Observer and Strategy pattern modules provide foundations for some of these future capabilities.

## 15. Conclusion

Wayne Sports League provides a centralized platform for managing multiple sports within one application.

The system combines public access to league information, member registration and authentication, and secure administrator management of clubs, players, matches, news and reports.

By supporting Football, Basketball, Cricket, Volleyball and Pickleball, the application extends beyond a traditional football league management system.

The project demonstrates the use of Python, Flask, SQLite, automated testing and established software design patterns.

The application also incorporates role-based access control and database migrations to support its growing functionality while preserving existing league records.

---

**Project Name:** Wayne Sports League Management System  
**Framework:** Flask  
**Programming Language:** Python  
**Database:** SQLite  
**Testing Framework:** pytest  
**Supported Sports:** Football, Basketball, Cricket, Volleyball and Pickleball  
**Development Environment:** Windows  
**Project Status:** Implemented and under testing