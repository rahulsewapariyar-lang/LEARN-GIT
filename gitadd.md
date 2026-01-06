Topic: Git Add — git add
⚙️ Syntax
git add [options] <filepattern>


Common Options:

. → Add all changes in the current directory and subdirectories

-A → Add all changes (including deletions)

-u → Add only modified and deleted files

-p → Interactively stage chunks of changes

-n / --dry-run → Preview files to be added without actually staging them

-v / --verbose → Show what is being added

🧪 Example
# Add a single file
git add hello.txt

# Add all files in the current directory
git add .

# Add all tracked files (including deletions)
git add -u

# Add interactively in chunks
git add -p

🎯 Application

git add is used to stage changes in your working directory before committing.

It tells Git which files should be included in the next commit.

Essential part of the Git workflow: edit files → git add → git commit.

🧭 Walkthrough

1️⃣ Make changes to files:

echo "Hello World" > hello.txt
echo "Git Add Example" > notes.txt


2️⃣ Check status:

git status


Output:

Untracked files:
  hello.txt
  notes.txt


3️⃣ Stage files:

git add hello.txt


Check status:

Changes to be committed:
  new file: hello.txt


4️⃣ Stage all files:

git add .


Now both hello.txt and notes.txt are staged.

5️⃣ Commit changes:

git commit -m "docs(git): add example files for git add"
