# Day 21: Create a Bare Git Repository

## Task
On the Storage Server (`ststor01`):

1. Install `git` using `yum`.
2. Create a bare repository named `/opt/ecommerce.git`.

## Solution

### 1. Install git
```bash
ssh natasha@ststor01
sudo yum install git -y
```

### 2. Create the bare repository
```bash
sudo git init --bare /opt/ecommerce.git
```

### 3. Verify
```bash
ls /opt/ecommerce.git
git --git-dir=/opt/ecommerce.git config core.bare
```
The second command should print `true`.

## What went wrong at first
- I ran `git init` inside `/opt`, which made a normal repository, not a bare one.
- Then I ran `git --bare init`, still without a name, so `/opt` itself became the repository. The task wanted a new folder called `ecommerce.git`.

## Key Takeaway
- `git init <path>` creates the folder and the repository in one step. Without a path, it uses the current folder.
- A normal repository has files to edit plus a `.git` folder with the history. A bare repository has only the history.
- You work in a normal repository and share through a bare one.
- Bare repository names end in `.git` by convention.