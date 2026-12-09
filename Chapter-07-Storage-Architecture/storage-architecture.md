
# Chapter 7 - Storage Architecture

## Project
Smart Team Task Manager

## 1. Proposed Storage Architecture

For the Smart Team Task Manager, SQL is selected as the primary database.

Redis can be used as a secondary storage technology for caching temporary data.

MongoDB is not required for the current version of the project because the main data has a structured format.

## 2. Data Classification

### A. Main Data - SQL Database

SQL will store the main and permanent data of the application:

- User information
- Task information
- Task status
- Task assignments
- User roles and permissions

**Reason:** These data have clear relationships and require data integrity and reliable transactions.

### B. Cache Data - Redis

Redis can be used to store temporary and frequently accessed data:

- Frequently requested task information
- User sessions
- Temporary counters

**Reason:** Redis is a fast Key-Value storage system that can reduce database load.

### C. Variable Data - MongoDB

MongoDB could be used if the application needs to store flexible and changing data, such as:

- Dynamic task metadata
- Additional task properties
- Flexible document-based information

**Reason:** MongoDB is a Document Database that supports flexible data structures.

MongoDB is not necessary for the current version of the project.

## 3. Technology Comparison

| Technology | Main Purpose | Decision |
|---|---|---|
| SQL | Main application data | Selected |
| Redis | Cache and temporary data | Optional |
| MongoDB | Flexible document data | Not required currently |

## 4. Architecture Overview

The application communicates with the SQL Database to store and retrieve its main data.

Redis can be added as a caching layer to improve performance.

MongoDB may be considered in the future if the application needs flexible document storage.

## 5. Conclusion

SQL is the best choice for the main data of the Smart Team Task Manager because the application contains structured data and relationships between users and tasks.

Redis can improve performance by caching frequently accessed data.

MongoDB is not necessary for the current requirements.
