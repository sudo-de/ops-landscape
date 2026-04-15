# Shell scripting

> Automate repetitive tasks. Glue tools together. Write scripts that would take you an hour to do manually in 10 seconds.

---

## Beginner

```bash
#!/bin/bash
# First line is the shebang — tells the OS which interpreter to use

# Variables
NAME="world"
echo "Hello, $NAME"
echo "Hello, ${NAME}!"     # braces needed before non-space chars

# User input
read -p "Enter your name: " NAME

# Conditionals
if [ "$NAME" == "admin" ]; then
  echo "Welcome back, admin"
elif [ "$NAME" == "" ]; then
  echo "No name given"
else
  echo "Hello, $NAME"
fi

# Comparisons
[ "$a" == "$b" ]      # string equal
[ "$a" != "$b" ]      # string not equal
[ -z "$a" ]           # string is empty
[ -n "$a" ]           # string is not empty
[ $x -eq $y ]         # numbers equal
[ $x -gt $y ]         # greater than
[ $x -lt $y ]         # less than
[ -f file.txt ]       # file exists
[ -d /var/log ]       # directory exists

# Loops
for i in 1 2 3 4 5; do
  echo "Number $i"
done

for file in *.log; do
  echo "Processing $file"
done

# While loop
count=0
while [ $count -lt 5 ]; do
  echo "Count: $count"
  ((count++))
done
```

---

## Advanced

```bash
#!/bin/bash
set -euo pipefail                  # always start scripts with this
# -e exit on error
# -u error on undefined variables
# -o pipefail exit if any pipe command fails

# Functions
log() {
  local level=$1; shift
  echo "[$(date +'%Y-%m-%dT%H:%M:%S')] [$level] $*" >&2
}

die() {
  log ERROR "$*"
  exit 1
}

# Error trapping
trap 'die "Error on line $LINENO"' ERR

# Arrays
fruits=("apple" "banana" "cherry")
echo "${fruits[0]}"               # apple
echo "${fruits[@]}"               # all elements
echo "${#fruits[@]}"              # count: 3

for fruit in "${fruits[@]}"; do
  echo "$fruit"
done

# Associative arrays (bash 4+)
declare -A config
config[host]="localhost"
config[port]="5432"
echo "${config[host]}"

# String manipulation
str="Hello, World!"
echo "${str,,}"                   # lowercase: hello, world!
echo "${str^^}"                   # uppercase: HELLO, WORLD!
echo "${str:0:5}"                 # substring: Hello
echo "${str/World/Bash}"          # replace: Hello, Bash!
echo "${str##*, }"                # after last comma: World!
echo "${str%,*}"                  # before comma: Hello

# Process substitution
diff <(sort file1.txt) <(sort file2.txt)

# Here documents
cat <<EOF > config.yaml
host: localhost
port: 5432
name: mydb
EOF

# Parallel execution
for server in web1 web2 web3; do
  ssh "$server" "sudo systemctl restart nginx" &
done
wait                              # wait for all background jobs
```

---

## Pro — production-grade scripts

```bash
#!/usr/bin/env bash
set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly LOG_FILE="/var/log/$(basename "$0" .sh).log"
readonly LOCK_FILE="/var/run/$(basename "$0" .sh).lock"

# Logging
log() { printf '%s [%s] %s\n' "$(date -u +%FT%TZ)" "${1}" "${*:2}" | tee -a "$LOG_FILE"; }
info()  { log INFO  "$@"; }
warn()  { log WARN  "$@" >&2; }
error() { log ERROR "$@" >&2; }
die()   { error "$@"; exit 1; }

# Locking — prevent concurrent runs
exec 9>"$LOCK_FILE"
flock -n 9 || die "Another instance is running"

# Cleanup on exit
cleanup() {
  local exit_code=$?
  rm -f "$LOCK_FILE"
  [[ $exit_code -ne 0 ]] && error "Script failed with exit code $exit_code"
}
trap cleanup EXIT

# Argument parsing
usage() {
  cat <<EOF
Usage: $(basename "$0") [OPTIONS]
Options:
  -e, --env     Environment (dev|staging|prod)
  -d, --dry-run Dry run mode
  -h, --help    Show this help
EOF
}

ENV=""
DRY_RUN=false

while [[ $# -gt 0 ]]; do
  case $1 in
    -e|--env)     ENV="$2"; shift 2 ;;
    -d|--dry-run) DRY_RUN=true; shift ;;
    -h|--help)    usage; exit 0 ;;
    *)            die "Unknown option: $1" ;;
  esac
done

[[ -z "$ENV" ]] && die "--env is required"
[[ "$ENV" =~ ^(dev|staging|prod)$ ]] || die "Invalid environment: $ENV"

# Retry function
retry() {
  local retries=3
  local delay=5
  local count=0
  until "$@"; do
    ((count++))
    [[ $count -ge $retries ]] && die "Command failed after $retries attempts: $*"
    warn "Attempt $count failed, retrying in ${delay}s..."
    sleep "$delay"
  done
}

# Main
main() {
  info "Starting deployment to $ENV"
  $DRY_RUN && info "DRY RUN MODE — no changes will be made"

  retry kubectl rollout status deployment/myapp -n "$ENV"

  info "Deployment complete"
}

main "$@"
```

---

## Resources

| Resource | Level |
|---|---|
| [The Linux Command Line](https://linuxcommand.org/tlcl.php) — ch. 24–36 | Beginner |
| [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls) | Advanced |
| [ShellCheck](https://www.shellcheck.net) — lint your scripts | All |
| [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html) | Advanced |
