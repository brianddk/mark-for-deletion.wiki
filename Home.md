Managed to add Wiki as a submodule!

Steps to make

1. `mkdir delme`
2. `git clone https://github.com/brianddk/mark-for-deletion.git .`
3. `git submodule add https://github.com/brianddk/mark-for-deletion.wiki.git wiki`
4. `clip < %template%\.git\config`
5. `npp .git\config` to fix up `[user]` section
6. `cd wiki`
7. `git rev-parse --git-path config` to find submodule config
8. `npp ..\.git\modules\wiki\config` to fix up `[user]` section
9. Commit all changes in submodule
1. `cd ..` and commit all changes to supermodule
1. `git submodule foreach --recursive 'git push' && git push`

NOTE: `git push --recurse-submodules=on-demand` fails, [see SO](https://stackoverflow.com/a/56236629/4634229)

Steps to clone (first time)

1. `mkdir delme`
2. `git clone --recursive https://github.com/brianddk/mark-for-deletion.git .`

Steps to update after clone

1. `git submodule update --init --recursive` first time only
2. `git pull --recurse-submodules`

Forced commit