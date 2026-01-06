Topic: Git Clone — git clone
⚙️ Syntax
git clone [options] <repository> [<directory>]


Common Options:

--bare → Clone as a bare repository (no working directory)

--branch <name> → Clone a specific branch

--depth <n> → Create a shallow clone with only the last n commits

-q / --quiet → Suppress output

🧪 Example
# Clone a remote repository into a folder
git clone https://github.com/user/project.git

# Clone into a specific local folder
git clone https://github.com/user/project.git myproject

# Clone a specific branch
git clone --branch develop https://github.com/user/project.git

# Clone a bare repository (no working directory)
git clone --bare https://github.com/user/project.git project.git

🎯 Application

git clone is used to copy an existing Git repository (local or remote) to your machine.

It copies all Git history, branches, and commits, and reconstructs a working directory (unless cloning bare).

Essential for collaboration — allows developers to get a full copy of a remote repository.

🧭 Walkthrough

1️⃣ Clone a remote repository:

git clone https://github.com/user/project.git


This creates:

project/
├── .git/
├── README.md
└── (all project files)


2️⃣ Clone into a custom folder:

git clone https://github.com/user/project.git myproject


3️⃣ Clone a specific branch:

git clone --branch feature-branch https://github.com/user/project.git


4️⃣ Clone as a bare repository (for remote usage):

git clone --bare https://github.com/user/project.git project.git


No working directory is created — only the Git metadata.
