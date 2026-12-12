# TeamBoard

**A multi-client task board for small teams, built in Java with TCP sockets and Swing.**

Managers assign and track team tasks, employees update progress, and everyone gets a private space for personal to-dos. One server handles many clients at once over a persistent, stateful TCP connection.

> Built for CSCI 2020U (Software Systems Development and Integration) at Ontario Tech University.

![Java](https://img.shields.io/badge/Java-11+-orange) ![Maven](https://img.shields.io/badge/build-Maven-blue) ![Swing](https://img.shields.io/badge/GUI-Swing-lightgrey)

## Demo

https://github.com/user-attachments/assets/f5a756f0-68c8-4e00-afde-52842bf8d57e

## Features

- **Login and roles:** two roles, Manager and Employee. The server enforces permissions on every command, not just in the GUI.
- **Team task board:** tasks have a title, assignee, priority (Low to Urgent), status (To Do to Done), due date, and notes. Rows are colour-coded by priority and status, and you can filter by status and priority.
- **Manager tools:** create and delete team tasks, and add or remove user accounts. Employees see only the tasks assigned to them.
- **Personal tasks:** every user has private tasks, grouped into named folders (Study, Work, and so on), separate from the team board.
- **Multi-client:** many users can be connected at the same time from different machines or windows.
- **Persistence:** tasks and users are saved to text files after every change and reloaded when the server starts, so data survives restarts.
- **Responsive GUI:** all network calls run in `SwingWorker` background threads, so the UI never freezes on a slow connection.

## How it works

```
 Client (Swing GUI)                          Server
 ┌──────────────────┐   TCP, port 8080   ┌─────────────────────────┐
 │ TaskFlowClient   │ ◄────────────────► │ TaskFlowServer          │
 │ LoginDialog      │  pipe-delimited    │  accept loop            │
 │ ServerConnection │  text commands     │   └─ ClientHandler      │
 │  (SwingWorker)   │                    │       (1 thread/client)  │
 └──────────────────┘                    │ DataStore (synchronized)│
                                         │   └─ text-file storage  │
                                         └─────────────────────────┘
```

- The server accepts connections in a loop and starts one `ClientHandler` thread per client.
- All handlers share a single `DataStore`. Every method that reads or changes shared state is `synchronized`, so concurrent clients cannot corrupt data.
- Clients and server talk through a small text protocol (see below). Replies start with `OK`, `DATA`, or `ERROR`.

## Project structure

```
src/main/java/taskflow/
├── common/    Protocol, Task, User (shared models and constants)
├── server/    TaskFlowServer, ClientHandler, DataStore
└── client/    TaskFlowClient, LoginDialog, ServerConnection, TaskTableModel
```

## Getting started

**Requirements:** Java 11 or later and Maven.

```bash
# 1. Build both runnable JARs
mvn package

# 2. Start the server (port 8080)
java -jar target/taskflow-server.jar

# 3. In another terminal, start a client (run it several times for several users)
java -jar target/taskflow-client.jar
```

In the login dialog, enter `localhost:8080` for a local run. To connect from another machine, use the server's IP address (for example `192.168.1.10:8080`) and make sure port 8080 is not blocked by a firewall.

Task and user data are stored in `taskflow_tasks.txt` and `taskflow_users.txt` in the server's working directory. Delete both files and restart the server to reset everything.

### Demo accounts

| Username   | Password  | Role     |
|:-----------|:----------|:---------|
| `manager`  | `pass123` | Manager  |
| `employee` | `pass123` | Employee |

These are for local demos only. Change them before using this anywhere real (see Known limitations).

## Protocol reference

Commands are pipe-delimited (`|`). Records in a `DATA` reply are separated by `~~`.

| Command | Who | Description |
|:--------|:----|:------------|
| `LOGIN\|user\|pass` | all | Authenticate. Replies `OK\|user\|role` or `ERROR\|reason` |
| `LOGOUT` | all | End the session |
| `GET_TASKS\|status\|priority` | all | List tasks visible to you, with optional filters |
| `UPDATE_STATUS\|id\|status` | all | Change a task's status |
| `UPDATE_NOTES\|id\|notes` | all | Edit a task's notes |
| `CREATE_TASK\|title\|desc\|assignee\|priority\|due` | Manager | Create a team task |
| `DELETE_TASK\|id` | Manager | Delete a team task |
| `GET_PERSONAL_TASKS` | all | List your personal tasks |
| `CREATE_PERSONAL_TASK\|title\|desc\|priority\|due\|folder` | all | Create a personal task |
| `DELETE_PERSONAL_TASK\|id` | all | Delete one of your personal tasks |
| `GET_FOLDERS\|user` | all | List folder names |
| `GET_USERS` | Manager | List all users and roles |
| `ADD_USER\|user\|pass\|role` | Manager | Create an account |
| `DELETE_USER\|user` | Manager | Delete an account (not your own) |

## Known limitations

This is a course project, and I'd change these before calling it production-ready:

- Passwords are stored and compared as plain text. They should be salted and hashed (for example BCrypt).
- Each change rewrites the whole data file, and the write is not atomic. Writing to a temporary file and renaming it would make a crash mid-write safe.
- There is no TLS, so traffic on port 8080 is unencrypted.
- There are no automated tests yet. `DataStore` would be the first place to add JUnit tests.
- Clients fetch fresh data when you press Refresh. The server does not push live updates.

## Roadmap

- [ ] Hash passwords and make file writes atomic
- [ ] JUnit tests for `DataStore` and protocol parsing
- [ ] Server-pushed live updates so boards refresh automatically
- [ ] Replace flat files with SQLite

## Authors

- **Rahil Vaghasia** ([@RahilVaghasia01](https://github.com/RahilVaghasia01)): server, protocol, authentication and roles, task features
- **Krisha Kandoi** ([@Krisha30](https://github.com/Krisha30)): GUI, personal folders, user management

Built with Java SE, Swing, and Maven.
