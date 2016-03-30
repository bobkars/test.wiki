https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/

https://www.linux.com/learn/tutorials/796387-beginning-git-and-github-for-linux-users/

http://longair.net/blog/2009/04/16/git-fetch-and-merge/

Our alternative approach has become **git fetch; git reset --hard origin/master** as part of our workflow. It blows away local changes, keeps you up to date with master BUT makes sure you don't just pull in new changes on top on current changes and make a mess. We've used it for a while and it basically feels a lot safer in practice. Just be sure to add/commit/stash any work-in-progress first !