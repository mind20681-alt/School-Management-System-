# School Management System Implementation Plan

## Goal
Build a complete desktop application named "School Management System" using Python (Tkinter) and MySQL. Implement CRUD operations, authentication, structured architecture, and automated testing as per the provided requirements.

## User Review Required
> [!IMPORTANT]  
> 1. **MySQL Configuration**: The database requires MySQL to be installed and running on `localhost:3306` with a `root` user. You mentioned `password = "your_password"`. Please confirm what the actual database password is, or I will leave it as `"your_password"` for you to update later.
> 2. **Database Initialization**: I will write a script to automatically create the `school_db` database, tables, and insert sample data.
> 3. **Git & GitHub**: I will initialize the local Git repository, create the requested branches, and commit the code. However, to `git push origin main`, I will need the remote GitHub repository URL. Please provide it if you want me to link and push it. Also, adding `shah7008` as a collaborator must be done through the GitHub website's settings page for your repository, as the Git CLI cannot manage GitHub repository access permissions.

## Proposed Changes

### Setup and Configuration
- [NEW] `requirements.txt`: Dependencies (tk, mysql-connector-python, pytest).
- [NEW] `README.md`: Project documentation, features, and setup instructions.
- [NEW] `setup_db.py`: A helper script to initialize the database and insert sample data.
- [NEW] `app/utils/db.py`: Database connection utility.
- [NEW] `app/utils/logger.py`: Logging configuration and setup.
- [NEW] `app/utils/styles.py`: UI styling constants (fonts, colors, etc.).

### Models (Data Layer)
- [NEW] `app/models/user_model.py`: User data representation.
- [NEW] `app/models/student_model.py`: Student data representation.
- [NEW] `app/models/teacher_model.py`: Teacher data representation.

### Services (Business Logic Layer)
- [NEW] `app/services/auth_service.py`: Login/authentication logic.
- [NEW] `app/services/student_service.py`: Student CRUD operations.
- [NEW] `app/services/teacher_service.py`: Teacher CRUD operations.
- [NEW] `app/services/attendance_service.py`: Attendance tracking logic.
- [NEW] `app/services/fee_service.py`: Fee tracking logic.

### Views (UI Layer - Tkinter)
- [NEW] `app/views/login.py`: Login screen UI.
- [NEW] `app/views/dashboard.py`: Main navigation dashboard.
- [NEW] `app/views/student.py`: Student management UI.
- [NEW] `app/views/teacher.py`: Teacher management UI.
- [NEW] `app/views/attendance.py`: Attendance management UI.
- [NEW] `app/views/fees.py`: Fees management UI.
- [NEW] `app/views/reports.py`: Reporting dashboard UI.

### Entry Point
- [NEW] `app/__init__.py`
- [NEW] `app/main.py`: Main application runner.

### Tests
- [NEW] `tests/test_auth.py`: Pytest for authentication service.
- [NEW] `tests/test_student.py`: Pytest for student CRUD service.

## Verification Plan

### Automated Tests
- Run `pytest tests/` to verify authentication and student logic (using a test database or mock).

### Manual Verification
- Run `python setup_db.py` to ensure the database initializes properly.
- Run `python app/main.py` to launch the application.
- Attempt login with the default admin credentials.
- Navigate through Dashboard to Student, Teacher, Attendance, and Fees screens.
- Perform a complete CRUD cycle on the Student and Teacher modules to verify DB integration.
