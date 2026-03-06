# macOS User and Group Setup Commands

> [!WARNING]
> These commands modify local users and groups on macOS. Run them carefully with administrator access.

## Step 1: Create Groups

```bash
sudo dseditgroup -o create admins
sudo dseditgroup -o create blue
sudo dseditgroup -o create red
sudo dseditgroup -o create purple
```

## Step 2: Create Admin Users

### admin-1

```bash
sudo sysadminctl -addUser admin-1 -password password123
sudo dscl . -create /Users/admin-1 UserShell /bin/sh
sudo dseditgroup -o edit -a admin-1 -t user admins
```

### admin-2

```bash
sudo sysadminctl -addUser admin-2 -password password123
sudo dscl . -create /Users/admin-2 UserShell /bin/sh
sudo dseditgroup -o edit -a admin-2 -t user admins
```

### admin-3

```bash
sudo sysadminctl -addUser admin-3 -password password123
sudo dscl . -create /Users/admin-3 UserShell /bin/sh
sudo dseditgroup -o edit -a admin-3 -t user admins
```

## Step 3: Create Blue Users

### blue-1

```bash
sudo sysadminctl -addUser blue-1 -password password123
sudo dscl . -create /Users/blue-1 UserShell /bin/bash
sudo dseditgroup -o edit -a blue-1 -t user blue
sudo dseditgroup -o edit -a blue-1 -t user purple
```

### blue-2

```bash
sudo sysadminctl -addUser blue-2 -password password123
sudo dscl . -create /Users/blue-2 UserShell /bin/bash
sudo dseditgroup -o edit -a blue-2 -t user blue
sudo dseditgroup -o edit -a blue-2 -t user purple
```

### blue-3

```bash
sudo sysadminctl -addUser blue-3 -password password123
sudo dscl . -create /Users/blue-3 UserShell /bin/bash
sudo dseditgroup -o edit -a blue-3 -t user blue
sudo dseditgroup -o edit -a blue-3 -t user purple
```

## Step 4: Create Red Users

### red-1

```bash
sudo sysadminctl -addUser red-1 -password password123
sudo dscl . -create /Users/red-1 UserShell /bin/bash
sudo dseditgroup -o edit -a red-1 -t user red
sudo dseditgroup -o edit -a red-1 -t user purple
```

### red-2

```bash
sudo sysadminctl -addUser red-2 -password password123
sudo dscl . -create /Users/red-2 UserShell /bin/bash
sudo dseditgroup -o edit -a red-2 -t user red
sudo dseditgroup -o edit -a red-2 -t user purple
```

### red-3

```bash
sudo sysadminctl -addUser red-3 -password password123
sudo dscl . -create /Users/red-3 UserShell /bin/bash
sudo dseditgroup -o edit -a red-3 -t user red
sudo dseditgroup -o edit -a red-3 -t user purple
```

## Step 5: Verify and Save Output

```bash
dscl . -list /Users | tail -n 15 > final.txt
echo "--- GROUPS ---" >> final.txt
dscl . -list /Groups | tail -n 15 >> final.txt
echo "--- MEMBERSHIP PROOF ---" >> final.txt
id blue-1 >> final.txt
id red-1 >> final.txt
```
