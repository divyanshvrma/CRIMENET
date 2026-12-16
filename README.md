@'
# CrimeNet – Police Case and FIR Management System

CrimeNet is a role-based Police Case and FIR Management System developed using C++ and Object-Oriented Programming.

## Features
- Admin Login and Dashboard
- Dispatcher Login and Dashboard
- Police Officer Login and Dashboard
- Password Masking
- File Handling
- Modular C++ Architecture

## Technologies
- C++
- Object-Oriented Programming
- File Handling
- STL

## Project Structure
- src/admin – Admin module
- src/dispatcher – Dispatcher module
- src/officer – Police Officer module
- src/models – User and Case classes
- src/main.cpp – Main application

## Compilation

Requires a Windows-compatible C++ compiler and MinGW.

```bash
g++ -std=c++17 src/main.cpp src/admin/Admin.cpp src/dispatcher/Dispatcher.cpp src/officer/PoliceOfficer.cpp src/models/User.cpp src/models/case.cpp -o CRIMENET.exe