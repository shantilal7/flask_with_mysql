<<<<<<< HEAD
## CloudLab


A lightweight web application built with **Python Flask and MySQL/MariaDB**, deployed on an **AWS EC2 instance**. This project is a hands-on cloud deployment exercise for practising Linux server administration, Python environment setup, database configuration, application deployment, and testing through an EC2 public IP address.

The application includes user registration, login, session management, a protected user dashboard, password reset functionality, and an administrator portal.

---

## Project Overview

| Item | Details |
|---|---|
| Project | Flask + MySQL Cloud Student Deployment Test |
| Cloud platform | Amazon Web Services (AWS) |
| Compute service | Amazon EC2 |
| Operating system | Linux on EC2 |
| Backend | Python / Flask |
| Database | MariaDB / MySQL |
| Database driver | PyMySQL |
| Application port | `5000` |
| Deployment access | EC2 public IPv4 address |

## Application Features

- **User Registration:** Creates user accounts and stores password hashes.
- **User Login:** Authenticates users using username or email.
- **Session Management:** Maintains authenticated user sessions.
- **User Dashboard:** Displays account details after login.
- **Password Reset:** Provides a password update flow.
- **Admin Portal:** Separate administrator login and dashboard.
- **User Directory:** Displays registered-user information to an administrator.
- **Database Status:** The home page displays whether the database connection is available.
- **Responsive Interface:** Dark glassmorphism-style interface with navigation and status messages.


## Architecture Diagram.

<img width="1536" height="1024" alt="Flask and MySQL AWS Deployment Architecture" src="https://github.com/user-attachments/assets/62eb79bf-43d8-4111-baaf-03871d76c871" />



## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the application on a cloud virtual machine |
| Linux | Server operating system and command-line administration |
| Python 3 | Application programming language |
| Flask | Python web framework |
| MariaDB / MySQL | Relational database |
| PyMySQL | Python-to-database connectivity |
| Git | Cloning and managing source code |
| HTML5 / CSS3 | Frontend structure and styling |
| Werkzeug | Password hashing |
| `venv` | Isolated Python environment |
| `python-dotenv` | Loads environment variables from `.env` |

---

# AWS EC2 Deployment

## 1. Launch an EC2 Instance

1. Sign in to the AWS Management Console.
2. Open **EC2**.
3. Launch an EC2 instance.
4. Select a Linux AMI.
5. Choose an instance type suitable for the lab.
6. Configure or select a key pair.
7. Configure the security group.
8. Launch the instance.

### Security Group Rules

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | Your public IP address | Secure server administration |
| Custom TCP | 5000 | Your public IP address | Testing the Flask application |

For production, use Gunicorn behind Nginx and enable HTTPS instead of exposing Flask's development server.

## 2. Connect to EC2 Using SSH

Connect using your EC2 key pair:

```bash
ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>
```

The SSH username depends on the Linux AMI. Amazon Linux commonly uses `ec2-user`, while Ubuntu commonly uses `ubuntu`.

## 3. Install Required Packages

Install the following packages on your EC2 instance:

- Python 3
- Python pip
- MariaDB server
- Git

The MariaDB server package used in this lab was:

```bash
mariadb105-server
```

Start the MariaDB service using the commands supported by your Linux distribution.

## 4. Clone the GitHub Repository

```bash
git clone <repository_url>
```

Navigate to the project directory:

```bash
cd flask_with_mysql
```

Replace `<repository_url>` with your actual GitHub repository URL.

## 5. Create and Activate Python Virtual Environment

Create the virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

After activation, `(venv)` should appear in your terminal prompt.

## 6. Configure Environment Variables

Create a `.env` file inside the project directory.

Add the following configuration:

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=cloud_test_db

SECRET_KEY=your_secret_key
PORT=5000
```

Update the database password and secret key according to your configuration.

**Note:** `.env` is a file, not a folder. Keep it alongside `app.py`.

## 7. Install Python Dependencies

Make sure your virtual environment is activated.

Run:

```bash
pip install -r requirements.txt
```

This installs all required Python packages.

## 8. Configure MariaDB Database

Log in to MariaDB:

```bash
sudo mariadb
```

Configure the MariaDB password according to your installation and ensure it matches the `.env` configuration.

### Create Database

Execute:

```sql
CREATE DATABASE IF NOT EXISTS cloud_test_db
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE cloud_test_db;
```

### Create Users Table

```sql
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('user', 'admin') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Insert Default Admin Account

The repository's `schema.sql` file contains the seed administrator account.

Use the complete password hash provided in that file.

Alternatively, import the schema directly:

```bash
mysql -u root -p < schema.sql
```

Avoid inserting the same administrator account twice.

## 9. Run the Flask Application

Before starting, verify:

- MariaDB is running.
- Database and users table are created.
- `.env` configuration is correct.
- Virtual environment is activated.
- Requirements are installed.

Start the application:

```bash
python app.py
```

The original lab test used:

```bash
sudo python app.py
```

However, running without `sudo` from the activated virtual environment is recommended.

Keep the Flask process running during testing.

## 10. For running in background 

```text
sudo gunicorn --bind 0.0.0.0:5000 app:app --deamon
```

## 11. Access Application Through EC2 Public IP

Open your browser and enter:

```text
http://<EC2-PUBLIC-IP>:5000
```

The application should now be accessible through your EC2 public IPv4 address.

### Troubleshooting

If the application does not open:

1. Check whether the EC2 instance is running.
2. Verify that Flask is running.
3. Check whether the application listens on `0.0.0.0`.
4. Verify inbound TCP port `5000` in the security group.
5. Check MariaDB service status.
6. Verify database credentials in `.env`.

---

# Application Testing

The following application flow was tested successfully.

1. Open the application home page.
2. Verify the database connection status.
3. Register a new user account.
4. Confirm the registration success message.
5. Log in using registered credentials.
6. Open the user dashboard.
7. Verify account information.
8. Check the deployment diagnostic message.
9. Log out from the application.


### 1. Application Home Page

<img width="1917" height="1078" alt="Screenshot 2026-12-01 181229" src="https://github.com/user-attachments/assets/191bbcf1-0e91-4ede-8957-2959ed7e9e50" />




### 2. Create Account

<img width="1917" height="1078" alt="Screenshot 2026-12-01 181546" src="https://github.com/user-attachments/assets/ad6c8792-d791-426b-81b7-de2608b2b814" />




### 3. User login

<img width="1917" height="1078" alt="Screenshot 2026-12-01 181538" src="https://github.com/user-attachments/assets/89d1a138-291b-42eb-b090-8d16e0dec27d" />




### 4. User Dashboard

<img width="1917" height="1075" alt="Screenshot 2026-12-01 181448" src="https://github.com/user-attachments/assets/24604e73-7ec9-4327-95cb-17c80b87d564" />





---

# Project Structure

```text
flask_with_mysql/
│
├── app.py
├── config.py
├── schema.sql
├── requirements.txt
├── .env.example
├── .env
├── .gitignore
├── README.md
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── reset_password.html
│   ├── dashboard.html
│   ├── admin_login.html
│   └── admin_dashboard.html
│
├── static/
│   └── css/
│       └── style.css
│
└── screenshots/
    ├── 01-home-page.png
    ├── 02-user-login.png
    ├── 03-user-dashboard.png
    ├── 04-deployment-diagnostic.png
    └── 05-registration.png
```

---

# Security Best Practices

- Never upload `.env` or private keys to GitHub.
- Add `.env` and `venv/` to `.gitignore`.
- Use a strong, randomly generated Flask secret key.
- Change default administrator credentials before public use.
- Create a dedicated MariaDB user for production applications instead of using root.
- Restrict SSH access to your own IP address.
- Never expose database port `3306` to the public internet.
- Use Gunicorn and Nginx for production deployment.
- Enable HTTPS for secure communication.

**Screenshot Privacy:** Review screenshots before publishing. Hide personal email addresses, passwords, public IP addresses, and other sensitive details.

# Learning Outcomes

Through this project, students can practise:

- Launching and accessing AWS EC2 instances.
- Connecting to Linux servers using SSH.
- Installing server-side packages.
- Cloning source code from GitHub.
- Creating and activating Python virtual environments.
- Managing application configuration through environment variables.
- Installing Python dependencies.
- Configuring MariaDB and creating database tables.
- Connecting Flask applications to relational databases.
- Running and testing web applications through EC2 public IP addresses.
- Troubleshooting application, database, and network connectivity.

---

# Conclusion

This project demonstrates the deployment of a Flask web application integrated with a MariaDB/MySQL database on an AWS EC2 instance.

It provides practical experience with cloud computing, Linux administration, Python, Git, database configuration, and web application deployment.

**Learn • Deploy • Connect • Test**
=======
# flask_with_mysql
>>>>>>> 3546c80a005ea1724a3556808aafc4edceb3d9ee
