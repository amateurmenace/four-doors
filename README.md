# Four Doors

The group app from AI Access Lab, Navigator Training, Week 2.

Open `index.html` in a browser. Each door leads to a tool built by one Navigator, in one folder.
There are eight doors to choose from: `price`, `rent`, `sign`, `thanks`, `away`, `raffle`, `returns`, `checklist`. Each Navigator takes one.
`example/index.html` is a finished tool, a tip splitter, to look at before you build yours.
A door stays shut until its `door.js` says `open: true`.

## Setting it up (instructor, once, before class)

In this folder:

    git init -b main
    git add .
    git commit -m "Four closed doors"
    gh repo create four-doors --private --source=. --push

Then invite each Navigator by GitHub username:

    gh api -X PUT repos/amateurmenace/four-doors/collaborators/THEIR-USERNAME

Each one accepts the invitation from their email before cloning.
