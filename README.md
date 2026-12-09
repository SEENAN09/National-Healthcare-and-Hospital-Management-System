# National Healthcare and Hospital Management System

A Database Management Systems semester project at Bahria University,
Islamabad. The application connects a national healthcare facility registry
to the daily operations of individual hospitals and clinics.

## Authors
- Abdullah Mehmood (01-134251-009)
- Seenan Bin Wahid (01-134251-078)

## Features
- Browse facilities by province and district and open a facility dashboard.
- Register patients in a shared directory and manage facility departments,
  staff, appointments, and outpatient, inpatient, and emergency encounters.
- Record consultations, diagnoses, prescriptions, lab orders, and procedures.
- Manage wards, beds, inpatient admissions, discharges, invoices, payments,
  inventory, and stock movements.
- View facility activity, appointments, admissions, revenue, outstanding
  balances, and items at or below their reorder level.
- Use stored procedures for admission, discharge, payment, and stock issue.

## Technology
Python, Flask, Jinja templates, HTML/CSS, pyodbc, and Microsoft SQL Server.
The base schema contains 35 tables, including the national registry,
clinical records, billing, and inventory. SSMS is used to install the
database and run the SQL demonstrations.

## Project files
| File | Purpose |
| --- | --- |
| `app.py` | Flask routes and database integration |
| `templates/` | HTML pages rendered by Flask |
| `static/` | CSS and static frontend assets |
| `requirements.txt` | Python dependencies |
| `.env.example` | Example local connection settings |
| `DBMSfinalproj(1).sql` | Base schema and reference data |
| `Additional_Constraints.sql` | 13 additional CHECK constraints |
| `Views_Reports_Transactions.sql` | Five reporting views and four procedures |
| `DBMS HOSPITAL.sql` | Earlier sample data and SSMS demonstrations |

## Local setup
1. Install Python 3.10 or later, SQL Server Express, SQL Server Management
   Studio, and Microsoft ODBC Driver 18 for SQL Server.

2. In SSMS, prepare the NationalHealthcare database. For a fresh install,
   use DBMSfinalproj(1).sql. In a working copy of the script, remove the
   initial unconditional CREATE DATABASE NationalHealthcare and the USE
   NationalHealthcare immediately after it. The later guarded block
   handles database creation and selection. If the full base schema is
   already installed, skip this script.

3. Run Additional_Constraints.sql and Views_Reports_Transactions.sql
   against NationalHealthcare. The latter supplies the views and
   procedures used by Reports and Transactions.

4. From Command Prompt in the project folder, run:


   ```bat
   py -3 -m venv venv
   venv\Scripts\activate.bat
   python -m pip install -r requirements.txt
   ```

5. Copy .env.example to .env if you do not have a local .env file. In .env,
   use the exact server name shown in your SSMS connection window.
   For a typical local SQL Server Express instance with Windows login:


   ```dotenv
   DB_SERVER=.\SQLEXPRESS
   DB_NAME=NationalHealthcare
   DB_DRIVER=ODBC Driver 18 for SQL Server
   DB_TRUSTED_CONNECTION=yes
   ```

   Set FLASK_SECRET_KEY to a unique local secret. Run the application
   under a Windows account that can access the database.

6. Start the application and open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser:


   ```bat
   python app.py
   ```

   Keep the terminal open while using the site. Press Ctrl+C to stop it.

## Sample data and demo
The base installer loads lookup values. A fresh installation needs
province, district, and facility rows before the dashboard can list sites.

DBMS HOSPITAL.sql contains earlier fictional sample data and SSMS tests.
Review it before running it against the final schema. The final bed
constraint uses Available, Occupied, and Maintenance. The older demo
inserts In Service and its occupancy view relies on that label. Adapt
the older bed statements and occupancy query to the final status model
before using them with the final checks. Existing incompatible rows
can prevent Additional_Constraints.sql from installing.

For a walkthrough, open a province, choose a facility, and browse its
modules. Register a fictional patient, book an appointment, and record
an encounter using a valid DepartmentService pair. Use Transactions
for admission, discharge, payment, and stock issue. For a payment demo,
create an invoice and add an invoice item before recording payment.
Use Reports to review results by facility and date where supported.

## Repository and scope
Commit the source files, SQL scripts, and .env.example. Keep .env,
venv/, and __pycache__/ out of the repository. Use fictional data for
demos and screenshots.

The Flask development server is intended for a local classroom demo.
The project does not implement application login, role permissions, or
an audit trail. Use the included report for the database diagrams,
relations, normalization examples, and SSMS validation results.
