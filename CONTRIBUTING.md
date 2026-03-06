1- Each developer has their own branch. Codex has the codex branch and only they can commit to it. Tom has their own branch.
2- Developers should commit as often as possible, commit small changes as soon as possible. Merging into main can be done after a certain quality standard is met.
3- Run code tests before committing to main. 
4- Verify results visually before committing to main. (codex can use a webdriver to interact with browser and then take screenshots to see what app looks like)
5- Ideally git should go forward mostly, but branching can be used to explore ideas ideas, or to identify when a bug was introduced by reverting/bisecting and running tests, and then cherry picking if necessary to apply the fix to master.
6- Codex should try not to overwrite code written by Tom. Tom code should be as important as user prompts.
7- Comments are a great way for communication to occur outside of prompts.
8- Human-agent conversations should be committed to the sessions/<session_id> folder
