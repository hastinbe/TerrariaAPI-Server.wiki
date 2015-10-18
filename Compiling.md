<h3>Setting up a Development Environment </h3>

##  Git Commands

Setting up:
```shell
    git config --global user.name $YOU
    git config --global user.email you@example.com
```

Fork the repo on GitHub then clone it locally and set up your pushurl.
```shell
    git clone git://github.com/$YOU/TerrariaAPI-Server.git
    cd TerrariaAPI-Server
    git config remote.origin.pushurl git@github.com:$YOU/TerrariaAPI-Server.git
```

Now add upstream so you can track it:
```shell
    git remote add upstream -f git://github.com/hastinbe/TerrariaAPI-Server.git
```

Do the same for any other repos you want to track.

Now sync with upstream:
```shell
    git fetch --all
    git checkout upstream/bleed
```

To work on something:
```shell
    git checkout -b myfeature
    ... hack, add, commit ...
```

Before publishing your changes it's a good idea to `rebase` them up to the latest upstream version:
```shell
    git fetch --all
    git rebase upstream/bleed
```

Now test that it still works. If so publish your changes:
```shell
    git push origin myfeature
```
