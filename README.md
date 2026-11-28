<div align="center">

<img src="FireTrack_logo.png" alt="FireTrack logo" width="140">

# FireTrack

### Smart fire incident reporting, response tracking, and fire safety NOC management

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)](https://leafletjs.com/)

</div>

## Overview

**FireTrack** is a web-based fire safety and emergency response management system created to improve how fire incidents are reported and how No Objection Certificate (NOC) applications are submitted, reviewed, and tracked.

Built in a college hackathon environment, FireTrack brings users, sub-stations, inspectors, and administrators into one practical dashboard. The platform combines incident details, interactive maps, weather context, application workflows, document uploads, reporting, and role-based access into a unified system designed for faster coordination and better accountability.

> 🏆 **Proud achievement:** FireTrack was developed for **Prayatan 2.0**, an inter-college project competition organized by **Acropolis Institute**, where the project secured a place in the **Top 3 finalists**.

## Key Features

### 🚨 Fire Incident Reporting

- Report incidents with time, location, cause, severity, occupants, and remarks
- Search locations through OpenStreetMap/Nominatim
- Select incident coordinates directly on an interactive Leaflet map
- Store latitude and longitude for precise incident records
- View dashboards and reports for recorded fire incidents

### 📝 Fire NOC Management

- Submit complete fire safety NOC applications
- Capture property, building, and applicant information
- Record fire extinguishers, alarms, emergency lighting, hydrants, and water supply details
- Upload ownership documents, approved plans, certificates, safety layouts, and supporting evidence
- Track applications and support review workflows

### 🗺️ Location and Emergency Awareness

- Interactive Leaflet/OpenStreetMap integration
- Location search and reverse geocoding
- Geographical coordinates stored with reports
- Weather information integrated into the dashboard
- Sub-station and incident-area information

### 👥 Role-Based Administration

- Session-based authentication
- Admin and user access levels
- Admin dashboards for operational oversight
- Sub-station management
- User management and profile settings
- Password change and recovery flows

### 📊 Operational Insights

- Response-time visualization
- Safety-score charts
- Weekly and monthly comparison helpers
- Dashboard summaries for pending NOCs and renewable requests
- Database backup utilities

## Technology Stack

| Layer | Technology |
|---|---|
| Backend | PHP |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3, JavaScript |
| UI | Bootstrap and custom styles |
| Maps | Leaflet.js, OpenStreetMap, Nominatim |
| Charts | Chart.js |
| Notifications | SweetAlert2 |
| Mail | PHPMailer via Composer |
| Server | Apache or PHP-compatible local server |

## Project Structure

```text
FireTrack/
├── index.php              # Login entry point
├── signup.php             # Account registration
├── usercheck.php          # Authentication handler
├── forgotpass.php         # Password recovery
├── logout.php             # Session cleanup
├── dbcon.php              # MySQL database connection
├── drp.sql                # Database schema and sample data
├── head.php               # Shared login-page assets
├── mail.php               # Mail handling
├── composer.json           # PHPMailer dependency
├── public/
│   ├── index.php           # Authenticated dashboard
│   ├── fire_report.php     # Incident reporting with map
│   ├── noc.php             # Fire NOC application form
│   ├── noc_applications.php
│   ├── view_noc_applications.php
│   ├── assigned_reports.php
│   ├── report_response.php
│   ├── sub_stations.php
│   ├── users.php
│   ├── settings.php
│   ├── chart.php
│   └── function.php        # Shared application helpers
├── public/assets/          # Images and dashboard assets
├── public/uploads/         # Uploaded application files
└── public/vendors/         # Frontend vendor libraries
```

## Database

The project uses a MySQL/MariaDB database named `fire_track`. The included `drp.sql` dump contains schemas for:

- `users` — accounts and access levels
- `fire_report` — fire incident records and map coordinates
- `noc_applications` — NOC application data and document paths
- Additional operational and reporting tables

## Getting Started

### Prerequisites

- PHP 8.x
- MySQL or MariaDB
- Apache or another PHP-capable web server
- Composer

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/Shivvardhan/FireTrack.git
cd FireTrack
```

2. **Install PHP dependencies**

```bash
composer install
```

3. **Create the database**

Import `drp.sql` using phpMyAdmin or the MySQL CLI:

```bash
mysql -u root -p < drp.sql
```

4. **Configure the database connection**

Update `dbcon.php` with your local MySQL credentials:

```php
$servername = "localhost";
$dbuser = "root";
$dbpassword = "";
$dbname = "fire_track";
```

5. **Run the application**

Place the project inside your web-server document root (for example, `htdocs` or `www`) and open:

```text
http://localhost/FireTrack/
```

> **Security note:** Before production deployment, replace the embedded credentials and MD5-based password handling with secure environment variables and password hashing such as `password_hash()` / `password_verify()`.

## Competition Journey

FireTrack was developed for **Prayatan 2.0**, an event organized by **Acropolis Institute**. The project was recognized among the **Top 3 finalists**, reflecting the team’s practical approach to combining emergency reporting, geolocation, NOC workflows, and administrative coordination in a usable web platform.

## Team

Developed by:

- **Shiv Vardhan Singh Sikawar**
- Other contributing FireTrack team members

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

Please document database or environment changes clearly so that another contributor can reproduce the setup.

## License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

**FireTrack — Bringing incidents, inspections, and fire safety workflows together.**

</div>
