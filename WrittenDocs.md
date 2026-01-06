-Conventional Commits
Maj.Min.Patch 
Conventional COmmits 
-Lightweight convention on top of commit messages (Set of rules).

Syntax / Structure 
<type> [optional scope]: <description>
[optional body]
[optional footer(s)]

fix- commit of type fix(patch)
feat-commit of type feature/feat (introduce new feature)

BREAKING CHANGE [ A change that is not backward compatible]
older versions can't use it anymore

BREAKING CHANGE: or appends !
after tyoe/scope introducing a breaking API change
other angular based recommendations

-build: chase that affect build system
-chore: routine tasks
-ci: continuous integration
-docs: documentonly changes
-style: code style changes(indents,formats)
-refactor: improve structure not features
-perf: performance 
-test : used for special purposes

function greet(name) {
  return "Hello " + name;
}

function greet({ firstName, lastName }) {
  return `Hello ${firstName} ${lastName}`;
}

feat(greet)!: change greet function to use object parameters

BREAKING CHANGE: greet(name) now requires an object { firstName, lastName }.

It denotes now you cannot use the same name function again

for practises we can use the 
chore: practises

: <space> (in footers)
-Advantages
i) Automatically Generating change logs.
feat: add login page
This will be automatically listed in features
ii)automatically determining a semantic version bump
fix: patch
feat: minor
BREAKING CHANGE: major
iii)Communicating nature of changes
iv)Triggering build and publish processes
-CI/CD pipelines can read commit types and decide what to do automatically
v)making it easier for people to contribute to your project allowing to explore a more structured commit history

Trunk Based Development

-A single trunk(branch) where all commits happen easing CI/CD
-Useful for small teams
-Integration Happens early.
-A branch exists only long enough( if short-lived to)
write a small piece of code
run tests locally
merge back into trunk

-Preintegrate testing -compile/build
                      - unit tests
                      - integration tests
prevent pushing breakable codes
git branch new branch
git checkout branch_name
git checkout -b branch_name //create and switch branch name
git switch branch name 
git merge the_branch_to merge