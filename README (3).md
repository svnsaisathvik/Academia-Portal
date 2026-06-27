# Academia Portal — Client-Server Course Registration System

A multi-client, multi-threaded course registration system built in C using POSIX sockets, pthreads, and binary file I/O. Supports three user roles — Admin, Faculty, and Student — each with a distinct set of operations over a TCP connection.

---

## Features

### Admin
- Add new students and faculty
- Activate / deactivate student accounts
- Update student and faculty details

### Faculty
- Add and remove offered courses (with seat capacity)
- View per-course enrollment lists

### Student
- Enroll in and unenroll from available courses
- View currently enrolled courses
- Change password

---

## Architecture

```
┌─────────────┐        TCP (port 8080)        ┌─────────────────────────────────┐
│  client.c   │  ──────────────────────────►  │           server.c              │
│             │  ◄──────────────────────────  │                                 │
│ Text-based  │                               │  pthread per client (detached)  │
│ interactive │                               │  3 mutex locks (student /       │
│   client    │                               │  faculty / course)              │
└─────────────┘                               │  Binary file storage            │
                                              └─────────────────────────────────┘
```

**Server** — listens on `0.0.0.0:8080`, accepts up to 100 concurrent clients. Each accepted connection spawns a detached `pthread` that handles the full session lifecycle (auth → menu loop → exit) independently.

**Client** — connects to `127.0.0.1:8080`, drives a prompt/response loop with the server until the user exits.

---

## Technical Details

### Sockets
- `AF_INET` / `SOCK_STREAM` (TCP)
- `SO_REUSEADDR | SO_REUSEPORT` set on server socket to avoid `bind()` failures on restart
- `BUFFER_SIZE = 1024` bytes per message

### Concurrency
| Mutex | Guards |
|---|---|
| `student_mutex` | `students.dat` reads and writes |
| `faculty_mutex` | `faculty.dat` reads and writes |
| `course_mutex` | Enrollment / unenrollment / seat updates |

All three are initialised with `PTHREAD_MUTEX_INITIALIZER`. Client threads are detached with `pthread_detach()` so they clean up automatically on exit.

### Persistent Storage
Data is stored in binary flat files using low-level system calls (`open`, `read`, `write`, `lseek`):

| File | Contents |
|---|---|
| `admin.dat` | Single `Admin` struct (created and seeded on first run) |
| `students.dat` | Array of `Student` structs |
| `faculty.dat` | Array of `Faculty` structs |

### Data Structures
```c
typedef struct {
    int  id;
    char username[50];
    char password[50];
    int  active;
    char courses[50][50];   // enrolled course names
    int  course_count;
} Student;

typedef struct {
    int  id;
    char username[50];
    char password[50];
    char courses[50][50];   // offered course names
    int  seats[50];         // remaining seats per course
    int  initial_seats[50]; // original capacity per course
    int  course_count;
} Faculty;

typedef struct {
    char username[50];
    char password[50];
} Admin;
```

### Signal Handling
A `SIGINT` handler (`Ctrl+C` on the server) destroys all three mutexes and exits cleanly, preventing resource leaks.

---

## Building

**Requirements:** GCC, POSIX-compatible OS (Linux / macOS / WSL)

```bash
# Compile server
gcc -o server server.c -lpthread

# Compile client
gcc -o client client.c
```

---

## Running

Open two terminals.

**Terminal 1 — start the server:**
```bash
./server
# Admin file created and initialized
# Server started on port 8080
```

**Terminal 2 — connect a client:**
```bash
./client
# Connected to Academia Portal Server
```

Multiple clients can connect simultaneously in separate terminals.

To stop the server gracefully:
```bash
Ctrl+C
```

---

## Default Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |

Admin creates all student and faculty accounts at runtime.

---

## Example Session

```
Welcome to Academia Portal
1. Admin
2. Faculty
3. Student
Enter your choice: 3
Enter username: sathvik
Enter password: Sathvik
Login successful

===== STUDENT MENU =====
1. Enroll to new Courses
2. Unenroll from already enrolled Courses
3. View enrolled Courses
4. Password Change
5. Exit
Enter your choice: 1
Available Courses:
- OS (Available seats: 50)
- C++ (Available seats: 50)
Enter course name to enroll: C++
Successfully enrolled in course
```

---

## Constants

| Constant | Value | Meaning |
|---|---|---|
| `PORT` | `8080` | Server listen port |
| `MAX_CLIENTS` | `100` | Listen backlog |
| `BUFFER_SIZE` | `1024` | Socket read/write buffer (bytes) |
| `MAX_COURSES` | `50` | Max courses per student / faculty |
| `MAX_SEATS` | `100` | Max seat capacity ceiling |

---

## Project Structure

```
.
├── server.c          # Server: socket setup, threading, all business logic
├── client.c          # Client: connection, prompt/response loop
├── admin.dat         # Created at first run (binary)
├── students.dat      # Created at first run (binary)
└── faculty.dat       # Created at first run (binary)
```

---

## Author

**SVN Sai Sathvik** (IMT2023001)  
Integrated M.Tech, Computer Science and Engineering  
IIIT Bangalore
