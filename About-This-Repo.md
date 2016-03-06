This is `kent\n` 's Gentoo Repo Fork.

Workflow is as follows:

* topic branches vs `gentoo/master` are stored in `kentnl/`
* each finished topic branch is regularly rebased against `gentoo/master`
* `for-gentoo` is regularly reconstructed by linearising and fast-forwarding
  all branches in `kentnl/`

So, for example:
```

--A              # upstream/master
   \b-----B      # kentfredric/kentnl/fix-foo
    \c----C      # kentfredric/kentnl/fix-bar
     \b'----B'c'----C'  # kentfredric/for-gentoo

A = Gentoo
B = Gentoo ... Subject dev-perl/Foo
C = Gentoo ... Subject dev-perl/Bar
B' = A..B rebased onto A
C' = A..C rebased onto B
D  =       "subject 
```

In real life, this tends to look like:
![](http://i.imgur.com/KlsTVAa.png)

I will:
* Upon request, re-publish all branches rebased against latest upstream ( I have an automation script )
* Upon seeing your propagations/merges, re-base all branches, eliminating redundant ones.

## Too much to pull?

The idea being you can pull the large branch or the short one, depending on energy.

So if my `for-gentoo` branch gets overwhelming, you can just pull one side branch,
and I'll rebase-it out of existence in `for-gentoo` and you can do it when you get around to it ;) 

## Interdependent Branches
In some cases, 2 branches may modify the same files in ways repeated git rebasing refuses to play nice with.
In such cases, I'll create "dependent" branches that continue from child branches to eliminate this source of conflict.

Eg:
![](http://i.imgur.com/LYUQ9gi.png)

Here, all 3 shown in a run modified sequential lines in `profiles/updates/1Q-2016` which introduced
merge conflicts, and the last required modifying files relocated in the second.


## Recommended `./.git/config` entry:

```ini
[remote "kentfredric"]
   url = https://github.com/kentfredric/gentoo.git
   fetch = +refs/heads/for-gentoo:refs/remotes/kentfredric/for-gentoo
   fetch = +refs/heads/kentnl/*:refs/remotes/kentfredric/kentnl/*
```