# SQL Server Automatic Daily Database Backup

## 📌 Overview
This project demonstrates how to configure an automatic daily backup
of a SQL Server database using a stored procedure and SQL Server Agent Job.

## 🚀 Features
- Automatic daily `.bak` file generation
- Date-wise backup naming
- SQL Server Agent job scheduling
- No manual backup required

## 🛠 Technologies Used
- SQL Server
- T-SQL
- SQL Server Agent

## 📂 Folder Structure
sql/
├── 01_create_backup_procedure.sql
├── 02_test_backup.sql

agent-job/
└── sql_server_agent_job_steps.txt



## ▶️ Setup Steps
1. Run the stored procedure script
2. Test backup execution
3. Create SQL Server Agent Job
4. Schedule job to run daily

## ✅ Result
- Daily database backup created automatically
- Backup stored as `.bak` file
