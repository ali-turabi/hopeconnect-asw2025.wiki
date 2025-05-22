### Welcome to the HopeConnect - Supporting Orphaned Children in Gaza After War wiki

## Introduction
HopeConnect is a backend API platform built to support orphaned children in Gaza after the war by streamlining donations, sponsorships, and support services. The project emphasizes transparency, efficiency, and security, providing a bridge between donors, sponsors, volunteers, and orphanages.

Developed using Node.js (Express.js) (or your chosen stack), the system follows RESTful API principles and utilizes MySQL for database management. It is designed with scalability and maintainability in mind, ensuring long-term adaptability to evolving needs.

## Project Structure
![image](https://github.com/user-attachments/assets/c47699b5-367e-4f76-971b-c96316541a6f)

The HopeConnect project is organized into a modular file structure to ensure clarity, maintainability, and scalability. Below is an overview of the main directories and files:

• controllers/: This folder contains all the controllers for handling the application's business logic. Each controller is responsible for a specific set of functionalities, such as managing items, handling deliveries, or processing rentals.

• config/: Defines associations and relationships between different models. This helps in establishing clear connections among various data entities, enhancing the consistency and integrity of data operations. 
• middleware/: Contains middleware functions used for request validation, authentication, and other preprocessing tasks to ensure data integrity and security throughout the application.

• models/: Holds the Sequelize models and raw SQL queries that define the application's database schema. This setup combines ORM and raw SQL for optimized data handling, allowing both easy model management and performance-oriented custom queries.

• routers/: This directory contains route definitions that map HTTP requests to their corresponding controller functions. By organizing routes here, we ensure that API endpoints are structured, organized, and easy to expand.

• utils/: A utility folder for helper functions and modules that support various parts of the application, reducing redundancy and improving code reuse.

• .env: Environment configuration file used to store sensitive information and environment-specific settings, such as API keys and database credentials. This file is excluded from version control for security.

• .gitignore: Specifies files and directories to be ignored by Git, including node_modules, .env, and other unnecessary files.

• index.js: The main entry point of the application, where the Express server is set up, middleware is applied, and routes are initialized.

• package.json and package-lock.json: These files define the project’s dependencies, scripts, and metadata, ensuring consistent development and deployment environments.

This structure facilitates a clean, organized, and scalable codebase, supporting both ease of development and future expansion of HopeConnect.


## Database Design
![image](https://github.com/user-attachments/assets/05212ca6-8b8e-45c6-ae43-0598c054166d)

