# Developer Cheatsheets

> Quick reference for everyday coding — TypeScript, PostgreSQL, Git, Linux, Docker.
> No fluff. Just the commands and patterns you actually use.

[![Stars](https://img.shields.io/github/stars/iamsajansaran/cheatsheets?style=flat-square)](https://github.com/iamsajansaran/cheatsheets/stargazers)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/iamsajansaran/cheatsheets/pulls)

---

## Cheatsheets

| Cheatsheet | Description |
|---|---|
| [TypeScript](#typescript) | Types, generics, utility types, patterns |
| [PostgreSQL](#postgresql) | Queries, indexes, migrations, admin |
| [Git](#git) | Everyday commands, branching, undoing things |
| [Linux](#linux) | Files, processes, networking, permissions |
| [Docker](#docker) | Images, containers, compose |

---

## TypeScript

### Basic Types
```typescript
string, number, boolean, null, undefined, void, never, any, unknown

// Arrays
string[]          // array of strings
Array<string>     // same thing

// Tuple
[string, number]  // exactly: string then number

// Object
{ name: string; age: number }

// Union
string | number

// Intersection
TypeA & TypeB
```

### Interface vs Type
```typescript
// Interface — for objects, extendable
interface User {
  id: string;
  name: string;
}
interface AdminUser extends User {
  role: 'admin';
}

// Type — for unions, primitives, computed
type Status = 'active' | 'inactive' | 'banned';
type ID = string | number;
type Keys = keyof User;  // 'id' | 'name'
```

### Utility Types
```typescript
Partial<T>          // all fields optional
Required<T>         // all fields required
Readonly<T>         // all fields readonly
Pick<T, K>          // pick specific fields
Omit<T, K>          // remove specific fields
Record<K, V>        // object with keys K and values V
Exclude<T, U>       // remove U from union T
Extract<T, U>       // keep only U from union T
NonNullable<T>      // remove null and undefined
ReturnType<T>       // return type of a function
Parameters<T>       // parameter types of a function
Awaited<T>          // unwrap Promise<T> to T
```

### Generics
```typescript
// Generic function
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

// Generic with constraint
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Generic interface
interface ApiResponse<T> {
  data: T;
  error: string | null;
  status: number;
}
```

### Type Guards
```typescript
// typeof guard
function process(value: string | number) {
  if (typeof value === 'string') {
    return value.toUpperCase();  // TypeScript knows it's string here
  }
  return value.toFixed(2);      // TypeScript knows it's number here
}

// instanceof guard
if (error instanceof ApiError) {
  console.log(error.statusCode);
}

// Custom type guard
function isUser(obj: unknown): obj is User {
  return typeof obj === 'object' && obj !== null && 'id' in obj;
}
```

### Async / Await Types
```typescript
async function fetchUser(id: string): Promise<User> { ... }

// Unwrap the promise type
type UserData = Awaited<ReturnType<typeof fetchUser>>; // User
```

### Common Patterns
```typescript
// Optional chaining
user?.address?.city

// Nullish coalescing
const name = user?.name ?? 'Anonymous';

// Non-null assertion (use sparingly)
const el = document.getElementById('app')!;

// as const
const STATUS = ['active', 'inactive'] as const;
type Status = typeof STATUS[number]; // 'active' | 'inactive'

// Satisfies operator (TypeScript 4.9+)
const config = {
  port: 3000,
  host: 'localhost',
} satisfies ServerConfig;
```

---

## PostgreSQL

### Most Used Commands
```sql
\l                    -- list databases
\c dbname             -- connect to database
\dt                   -- list tables
\d tablename          -- describe table
\di                   -- list indexes
\du                   -- list users/roles
\timing               -- toggle query timing
\x                    -- toggle expanded output
```

### Quick Queries
```sql
-- Count rows in all tables
SELECT schemaname, relname, n_live_tup
FROM pg_stat_user_tables ORDER BY n_live_tup DESC;

-- Table sizes
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC;

-- Active connections
SELECT pid, usename, application_name, state, query
FROM pg_stat_activity WHERE state != 'idle';

-- Kill a query
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE pid = <PID>;

-- Slow queries (requires pg_stat_statements)
SELECT query, mean_exec_time, calls FROM pg_stat_statements
ORDER BY mean_exec_time DESC LIMIT 10;
```

### Index Commands
```sql
-- Create (blocks writes)
CREATE INDEX idx_name ON table(column);

-- Create without blocking production
CREATE INDEX CONCURRENTLY idx_name ON table(column);

-- Composite
CREATE INDEX idx_name ON table(col1, col2 DESC);

-- Partial
CREATE INDEX idx_name ON table(col) WHERE deleted_at IS NULL;

-- Drop
DROP INDEX CONCURRENTLY idx_name;

-- List unused indexes
SELECT indexname, idx_scan FROM pg_stat_user_indexes WHERE idx_scan = 0;
```

### Migration Cheatsheet
```sql
-- Safe column add
ALTER TABLE t ADD COLUMN col VARCHAR;           -- nullable first
-- backfill in batches, then:
ALTER TABLE t ALTER COLUMN col SET NOT NULL;    -- after backfill

-- Rename column safely
ALTER TABLE t ADD COLUMN new_name VARCHAR;      -- add new
-- backfill, switch code, then:
ALTER TABLE t DROP COLUMN old_name;             -- drop old

-- Safe index add
CREATE INDEX CONCURRENTLY idx ON t(col);        -- non-blocking

-- Never do on large tables:
ALTER TABLE t ADD COLUMN col VARCHAR NOT NULL DEFAULT 'x'; -- rewrites all rows
CREATE INDEX idx ON t(col);                     -- blocks all writes
```

---

## Git

### Everyday Commands
```bash
git status                    # what changed
git diff                      # unstaged changes
git diff --staged             # staged changes
git log --oneline -10         # last 10 commits
git log --oneline --graph     # branch graph

git add file.ts               # stage a file
git add -p                    # stage hunks interactively
git commit -m "message"       # commit
git push                      # push to remote
git pull                      # pull from remote
```

### Branching
```bash
git branch                    # list local branches
git branch -a                 # list all branches
git checkout -b feature/x     # create + switch
git switch main               # switch branch (modern)
git merge feature/x           # merge into current
git rebase main               # rebase onto main
git branch -d feature/x       # delete merged branch
git branch -D feature/x       # force delete
```

### Undoing Things
```bash
# Undo last commit (keep changes staged)
git reset --soft HEAD~1

# Undo last commit (keep changes unstaged)
git reset HEAD~1

# Discard all local changes (DANGEROUS)
git reset --hard HEAD

# Revert a specific commit (safe, creates new commit)
git revert <commit-hash>

# Unstage a file
git restore --staged file.ts

# Discard changes in a file
git restore file.ts

# Recover a deleted branch
git reflog                    # find the commit hash
git checkout -b recovered <hash>
```

### Stash
```bash
git stash                     # stash changes
git stash save "description"  # stash with name
git stash list                # list stashes
git stash pop                 # apply + remove latest
git stash apply stash@{2}     # apply specific stash
git stash drop stash@{0}      # delete a stash
```

### Useful Tricks
```bash
# See who changed a line
git blame file.ts

# Search commit messages
git log --grep="fix auth"

# Search code changes
git log -S "functionName"

# Show changes in a commit
git show <commit-hash>

# Cherry-pick a commit from another branch
git cherry-pick <commit-hash>

# Find which commit introduced a bug (binary search)
git bisect start
git bisect bad                # current commit is bad
git bisect good <hash>        # last known good commit
```

---

## Linux

### Files & Directories
```bash
ls -la                        # list with hidden files + details
pwd                           # current directory
mkdir -p path/to/dir          # create nested dirs
cp -r src/ dest/              # copy directory
mv old new                    # move/rename
rm -rf dir/                   # delete directory (careful!)
find . -name "*.ts" -type f   # find files by pattern
du -sh *                      # folder sizes
df -h                         # disk usage
```

### File Content
```bash
cat file.txt                  # print file
less file.txt                 # scroll through file
head -20 file.txt             # first 20 lines
tail -f file.log              # follow log in real time
grep -r "searchterm" .        # search in files
grep -r "term" . --include="*.ts"  # search in .ts files
wc -l file.txt                # count lines
```

### Processes
```bash
ps aux                        # all running processes
top / htop                    # live process monitor
kill <pid>                    # kill process
kill -9 <pid>                 # force kill
lsof -i :3000                 # what's using port 3000
pkill node                    # kill by name
nohup command &               # run in background
```

### Networking
```bash
curl -X POST https://api.example.com/endpoint \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"key": "value"}'

curl -I https://example.com   # headers only
wget https://example.com/file # download file
netstat -tulnp                # open ports
ping hostname                 # check connectivity
ssh user@host                 # SSH into server
scp file.txt user@host:/path  # copy file to server
```

### Permissions
```bash
chmod 755 file                # rwxr-xr-x
chmod +x script.sh            # make executable
chown user:group file         # change owner
sudo command                  # run as root
```

---

## Docker

### Images
```bash
docker build -t myapp:latest .           # build image
docker build -t myapp:latest -f Dockerfile.prod .  # custom Dockerfile
docker images                            # list images
docker rmi myapp:latest                  # delete image
docker pull node:20-alpine               # pull from registry
docker push myrepo/myapp:latest          # push to registry
```

### Containers
```bash
docker run -p 3000:3000 myapp            # run container
docker run -d -p 3000:3000 myapp         # run detached
docker run -it node:20 sh                # interactive shell
docker ps                                # running containers
docker ps -a                             # all containers
docker stop <id>                         # stop container
docker rm <id>                           # remove container
docker logs <id>                         # view logs
docker logs -f <id>                      # follow logs
docker exec -it <id> sh                  # shell into container
```

### Docker Compose
```bash
docker compose up                        # start all services
docker compose up -d                     # start detached
docker compose up --build                # rebuild + start
docker compose down                      # stop + remove
docker compose down -v                   # stop + remove + volumes
docker compose logs -f service           # follow logs
docker compose exec service sh           # shell into service
docker compose ps                        # list services
```

### Cleanup
```bash
docker system prune                      # remove unused everything
docker system prune -a                   # remove ALL unused images too
docker volume prune                      # remove unused volumes
docker image prune                       # remove dangling images
```

---

## Contributing

Missing something you use every day? Open a PR — keep it concise, real-world, and copy-paste ready.

---

## Author

**Sajan Saran** — [@iamsajansaran](https://github.com/iamsajansaran)

*⭐ Star this repo if it saves you a tab.*
