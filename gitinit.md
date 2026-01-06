Topic: Git Initialization — git init
⚙️ Syntax
git init [options] [<directory>]


Common Options:

--bare → Create a bare repository (no working directory)

--initial-branch=<name> → Set the initial branch name (e.g., main)

-q / --quiet → Suppress output

🧪 Example
# Initialize a new repository in the current folder
git init

# Initialize a repository in a specific folder
git init myproject

# Initialize with a custom initial branch
git init --initial-branch=main

🎯 Application

git init is used to turn an existing folder into a Git repository.

It creates a hidden .git/ directory that stores all version control metadata (commits, branches, configs, and history).

After initializing, you can start tracking files using:

git add .
git commit -m "Initial commit"

🧭 Walkthrough

1️⃣ Create or navigate to your project folder:


├── .git/
Now Git will track every change you make in this folder.git add .
git commit -m "Initial commit"


3️⃣ Start tracking changes:

└── (your files)



myproject/
🧱 This creates:

git init

mkdir myproject

2️⃣ Initialize Git:
cd myproject
