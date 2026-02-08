# whatsapp-claude

connect whatsapp to claude code. send a message to yourself, claude code runs the task, sends the result back.

```
whatsapp → whatsapp-bot.js → claude code cli → response → whatsapp
```

## features

- `/claude <task>` - run any task with claude code
- `/cc <task>` - continue a previous conversation session
- `/cancel` - kill a running task
- `/status` - check if a task is running
- message queue - send multiple tasks, they run sequentially
- image/file support - attach media to your message, claude receives it
- markdown → whatsapp formatting - bold, headings, links auto-convert
- 30-minute task timeout - kills hung tasks automatically

## how it works

1. you message yourself on whatsapp: `/claude list files in this project`
2. the bot picks it up (polls every 2 seconds)
3. spawns `claude -p "list files in this project" --dangerously-skip-permissions`
4. claude code runs the task
5. result gets sent back to your whatsapp

## setup

### prerequisites

- [node.js](https://nodejs.org/) (v18+)
- [claude code cli](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated

### install

```bash
git clone https://github.com/LcCompany/whatsapp-claude.git
cd whatsapp-claude
npm install
```

### run

```bash
node whatsapp-bot.js
```

1. scan the qr code with whatsapp (first time only)
2. send `/claude hello` to yourself
3. wait for the response

## usage

send messages to your own chat:

```
/claude what time is it
/claude summarize this project
/claude create a python script that prints hello world
```

### continue a session

use `/cc` to continue from the previous conversation:

```
/cc now add error handling to that script
/cc explain what you just changed
```

### cancel a running task

```
/cancel
```

### check task status

```
/status
```

### send images or files

attach a file to your message with a `/claude` command. the media gets downloaded and passed to claude code as a file path.

### message queue

if you send a new `/claude` task while one is running, it gets queued and runs after the current task finishes. you'll see your position in the queue.

## run on a schedule (cron)

you can set up cron jobs to have claude code run tasks automatically on a schedule. add these to your crontab (`crontab -e`):

```bash
# run a daily summary every morning at 9am
0 9 * * * cd /path/to/your/project && claude -p "give me a summary of yesterday's git commits" --dangerously-skip-permissions >> /tmp/claude-cron.log 2>&1

# check for security updates every monday at 8am
0 8 * * 1 cd /path/to/your/project && claude -p "check for outdated npm packages and list any with security vulnerabilities" --dangerously-skip-permissions >> /tmp/claude-cron.log 2>&1

# run tests and report every night at midnight
0 0 * * * cd /path/to/your/project && claude -p "run the test suite and summarize any failures" --dangerously-skip-permissions >> /tmp/claude-cron.log 2>&1
```

you can also combine cron with whatsapp - have cron trigger a task and pipe the result to whatsapp using the bot.

## config

- `WORKSPACE` in `whatsapp-bot.js` - defaults to `process.cwd()`, change to set claude code's working directory
- `--dangerously-skip-permissions` - removes permission prompts so claude code runs autonomously. remove this flag if you want manual approval for each action
- `POLL_INTERVAL` - how often to check for new messages (default: 2000ms)
- `TASK_TIMEOUT_MS` - max task duration before auto-kill (default: 30 minutes)

## how it works (technical)

- uses [whatsapp-web.js](https://github.com/pedroslopez/whatsapp-web.js) to connect to whatsapp
- polls your "message yourself" chat every 2 seconds
- spawns claude code as a child process with `-p` (prompt mode)
- captures stdout, strips ansi codes, converts markdown to whatsapp formatting
- chunks output to 4000 chars (whatsapp limit)
- sends result back with retry logic (3 attempts, 3s between)
- queues multiple tasks and processes them sequentially
- media attachments are saved to temp, passed to claude, then cleaned up

## notes

- whatsapp-web.js is not an official api - it can break when whatsapp updates their web client
- first run opens a chromium browser for whatsapp web authentication
- session persists in `.wwebjs_auth/` so you only scan qr once
- claude code needs to be installed and authenticated separately (`claude login`)

## license

mit
