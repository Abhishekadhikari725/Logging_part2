# Tally Counter REST API

A simple Node.js REST API that counts, reads, and resets a tally counter.  
Built with **Express** and **Winston** for logging.

---

##  Installation

```bash
# Clone the repository
git clone https://github.com/Abhishekadhikari725/Logging_part2.git

# Go into the project folder
cd Logging_part2

# Install dependencies
npm install

```

## Run the App
```bash
node src/main.js
```

Server will start at http://localhost:3000

## API Endpoints
| Method | Endpoint            | Description                |
| ------ | ------------------- | -------------------------- |
| GET    | `/counter-increase` | Increases the counter by 1 |
| GET    | `/counter-read`     | Returns current count      |
| GET    | `/counter-reset`    | Resets counter to 0        |


## Logging

Logs are saved automatically in the logs/ folder:

- combined.log — all logs

- error.log — only errors


## Versions
| Tool    | Version |
| ------- | ------- |
| Node.js | 18.x    |
| Express | 4.18.2  |
| Winston | 3.11.0  |

## Author
Abhishek Kadhikari