
# Python Flask Application Deployment with MariaDB on AWS EC2

## Project Overview

This project demonstrates the deployment of a Python Flask web application on AWS EC2 using Amazon Linux 2023, Gunicorn, and MariaDB.

The primary objective is to gain hands-on experience in cloud infrastructure, Linux server administration, application deployment, database integration, user authentication, and troubleshooting.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud server hosting |
| Amazon Linux 2023 | Server operating system |
| Python | Backend programming |
| Flask | Web application framework |
| Gunicorn | WSGI application server |
| MariaDB / MySQL | Database management |
| PyMySQL | Python database connectivity |
| HTML & CSS | Frontend interface |
| Werkzeug | Password hashing |
| Git & GitHub | Version control |
| SSH | Remote server administration |

## Application Features

- User registration and authentication
- Separate user and administrator login pages
- User dashboard
- Password hashing
- Database connectivity status
- Session management
- Responsive frontend interface
- Persistent database storage

## Project Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[AWS Security Group - Port 5000]
    B --> C[AWS EC2 - Amazon Linux]
    C --> D[Gunicorn WSGI Server]
    D --> E[Python Flask Application]
    E --> F[HTML and CSS Templates]
    E --> G[PyMySQL Connector]
    G --> H[MariaDB Database - Port 3306]
    H --> I[Users Table]
```

## 1. AWS EC2 Instance Configuration

- Launch an EC2 instance using Amazon Linux 2023.
- Configure the security group.
- Connect to the instance using SSH.

### Security Group Configuration

| Protocol | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote server access |
| Custom TCP | 5000 | Flask application access |

Restrict both ports to your IP address during testing.

Port 3306 does not need to be publicly accessible because MariaDB is running on the same EC2 instance.

## 2. Update the System and Install Packages

```bash
sudo yum update -y

sudo yum install git python3 python3-pip -y
```

Verify installation:

```bash
git --version
python3 --version
pip3 --version
```

## 3. Clone the GitHub Repository

```bash
git clone https://github.com/Sushant123456789/flask_with_mysql.git

cd flask_with_mysql

ls -la
```

## 4. Create a Python Virtual Environment

A virtual environment isolates project dependencies from system-wide Python packages.

```bash
python3 -m venv pyy
```

Activate the virtual environment:

```bash
source pyy/bin/activate
```

## 5. Install Application Dependencies

```bash
pip install -r requirements.txt
```

Install Gunicorn:

```bash
pip install gunicorn
```

Verify installed packages:

```bash
pip list
```

## 6. Install MariaDB Database Server

MariaDB is a relational database management system used to store user registration details, authentication information, and account roles.

```bash
sudo yum install mariadb105-server -y
```

Start MariaDB:

```bash
sudo systemctl start mariadb
```

Enable MariaDB at system startup:

```bash
sudo systemctl enable mariadb
```

Check service status:

```bash
sudo systemctl status mariadb
```

## 7. Secure MariaDB Installation

```bash
sudo mysql_secure_installation
```

Configure the database root password as prompted, remove anonymous users, and disable remote root login.

Log in to MariaDB:

```bash
mysql -u root -p
```

If root uses socket authentication, use:

```bash
sudo mariadb
```

## 8. Create the Database

```sql
CREATE DATABASE IF NOT EXISTS cloud_test_db;

USE cloud_test_db;

SHOW DATABASES;
```

## 9. Create the Users Table

```sql
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('user', 'admin') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Verify the table:

```sql
SHOW TABLES;

DESC users;
```

### Database Schema

| Column | Purpose |
|---|---|
| id | Unique user identification |
| username | Unique account username |
| email | User email address |
| password_hash | Hashed user password |
| role | User or administrator role |
| created_at | Account registration timestamp |

## 10. Create a Dedicated Database User

Using a dedicated database account is more secure than connecting the application as root.

```sql
CREATE USER 'flaskuser'@'localhost'
IDENTIFIED BY 'YourStrongDBPassword';

GRANT SELECT, INSERT, UPDATE, DELETE
ON cloud_test_db.*
TO 'flaskuser'@'localhost';

FLUSH PRIVILEGES;

EXIT;
```

Replace the example password with a strong, unique password.

## 11. Configure Environment Variables

Environment variables allow the application to access database credentials without hardcoding them into the source code.

```bash
cp .env.example .env

nano .env
```

Configure the following values:

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=flaskuser
MYSQL_PASSWORD=YourStrongDBPassword
MYSQL_DB=cloud_test_db

SECRET_KEY=ReplaceWithRandomSecretKey
FLASK_ENV=production
PORT=5000
```

Generate a random secret key:

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

Copy the generated key into the SECRET_KEY field.

Protect the environment file:

```bash
chmod 600 .env
```

Never upload the .env file or database credentials to GitHub.

## 12. Create the Administrator Account

The application uses Werkzeug password hashing instead of storing passwords as plain text.

Generate a password hash from the activated virtual environment:

```bash
python3 -c "from werkzeug.security import generate_password_hash; from getpass import getpass; print(generate_password_hash(getpass('Admin password: ')))"
```

Copy the generated password hash.

Log in to MariaDB:

```bash
mysql -u root -p cloud_test_db
```

Create the administrator account:

```sql
INSERT INTO users (
    username,
    email,
    password_hash,
    role
)
VALUES (
    'admin',
    'admin@example.com',
    'REPLACE_WITH_ACTUAL_GENERATED_HASH',
    'admin'
);
```

Replace the placeholder with the actual generated hash before executing the query.

Verify the administrator account:

```sql
SELECT id, username, role, created_at
FROM users;

EXIT;
```

## 13. Test Database Connectivity

```bash
python3 -c "import pymysql; from config import Config; conn = pymysql.connect(host=Config.MYSQL_HOST, port=Config.MYSQL_PORT, user=Config.MYSQL_USER, password=Config.MYSQL_PASSWORD, database=Config.MYSQL_DB); print('Database connection successful'); conn.close()"
```

## 14. Run the Flask Application

For initial development testing:

```bash
python3 app.py
```

Access the application using:

```text
http://YOUR_EC2_PUBLIC_IP:5000
```

Stop the development server using Ctrl+C before starting Gunicorn.

## 15. Deploy the Application Using Gunicorn

Gunicorn is a WSGI application server that handles HTTP requests and executes the Flask application.

Start Gunicorn:

```bash
gunicorn --bind 0.0.0.0:5000 app:app --daemon
```

Verify the running process:

```bash
pgrep -af gunicorn
```

Verify the listening port:

```bash
sudo ss -ltnp | grep :5000
```

### Stop Gunicorn

For a dedicated lab instance running only this Gunicorn application:

```bash
pkill -f 'gunicorn.*app:app'
```

### Run Gunicorn with Application Logs

As an alternative to daemon mode:

```bash
nohup gunicorn --bind 0.0.0.0:5000 app:app > app.log 2>&1 &
```

Monitor application logs:

```bash
tail -f app.log
```

## 16. Frontend and Backend Integration

### Frontend

The frontend is responsible for the user interface and user interaction.

- HTML templates
- CSS styling
- Registration forms
- Login forms
- User dashboard
- Administrator portal

### Backend

The Flask backend processes incoming requests and communicates with MariaDB.

- HTTP request handling
- Application routing
- User registration
- Authentication
- Password hashing
- Session management
- Database queries

### Database

MariaDB stores user information persistently.

- Usernames and email addresses
- Hashed passwords
- Account roles
- Registration timestamps

## 17. Application Workflow

1. The user accesses the application through the EC2 public IP.
2. Gunicorn receives the HTTP request.
3. Flask processes the request.
4. The frontend displays the registration or login page.
5. Flask communicates with MariaDB through PyMySQL.
6. MariaDB stores or retrieves user information.
7. Flask returns the appropriate response.
8. Authenticated users can access their dashboard.

## 18. Application Endpoints

| Endpoint | Description |
|---|---|
| / | Application homepage |
| /register | User registration |
| /login | User authentication |
| /dashboard | User dashboard |
| /admin/login | Administrator login |

## 19. Verify Registered Users

After registering a user through the frontend, verify the database entry.

```bash
mysql -u root -p
```

```sql
USE cloud_test_db;

SELECT id, username, role, created_at
FROM users;
```

## 20. Project Structure

```text
flask_with_mysql/
├── app.py
├── config.py
├── requirements.txt
├── schema.sql
├── .env.example
├── .gitignore
├── README.md
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   ├── admin_login.html
│   ├── admin_dashboard.html
│   └── reset_password.html
└── static/
    └── css/
        └── style.css
```

## 21. Project Screenshots

### Application Homepage

![Homepage](screenshots/homepage.webp)

### User Registration and Login

![User Login](screenshots/login.webp)

### User Dashboard

![Dashboard](screenshots/dashboard.webp)

### Administrator Login

![Admin Login](screenshots/admin-login.webp)

### MariaDB Database Schema

![Database Schema](screenshots/database-schema.png)

## 22. Troubleshooting

| Issue | Solution |
|---|---|
| Port 5000 already in use | Identify and stop the existing application process |
| Database connection failed | Verify MariaDB status and .env configuration |
| Access denied for database user | Verify database credentials and permissions |
| Admin login failed | Verify the generated password hash and account role |
| Application not accessible | Verify security group and listening port |
| Missing Python packages | Activate the virtual environment and install dependencies |

Useful troubleshooting commands:

```bash
sudo systemctl status mariadb

sudo journalctl -u mariadb

sudo ss -ltnp | grep :5000

pgrep -af gunicorn

tail -n 30 app.log
```

## 23. Project Outcomes

- Successfully deployed a Python Flask application on AWS EC2.
- Established connectivity between the Flask backend and MariaDB.
- Verified user registration, authentication, and dashboard functionality.
- Configured a WSGI application server using Gunicorn.
- Gained practical experience in Linux administration and database management.
- Improved troubleshooting skills by resolving database authentication and application port conflicts.

## 24. Skills Gained

- AWS Cloud Infrastructure
- Linux Server Administration
- Python Flask Application Deployment
- Gunicorn Configuration
- Database Administration
- SQL Queries
- Environment Variable Configuration
- User Authentication
- Password Hashing
- Network Security
- Application Troubleshooting
- Git and GitHub

## 25. Future Enhancements

- Nginx reverse proxy integration
- HTTPS and SSL/TLS certificate configuration
- Jenkins CI/CD deployment automation
- Docker containerization
- Amazon RDS integration
- CloudWatch monitoring and logging
- Automated database backups
- Gunicorn service management using systemd
- Security review of authentication and password reset functionality

## Conclusion

This project provided practical experience in deploying a database-driven web application on AWS cloud infrastructure and understanding the interaction between frontend, backend, application servers, and relational databases.

## Deployment By

**Shivam Zore**

Aspiring AWS Cloud and DevOps Engineer

GitHub: https://github.com/zoreshivam77-boop

## Original Application Repository

https://github.com/Sushant123456789/flask_with_mysql

Credit to the original application developer. This README documents my hands-on AWS deployment, database configuration, testing, and troubleshooting experience.
