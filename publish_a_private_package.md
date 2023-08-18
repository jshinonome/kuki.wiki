## Publish a Private Package

### Set up a Private Repo on Github

https://github.com/githubUsername/a-kuki-pkg-name

### Set up a New Token

[New personal access token (classic)](https://github.com/settings/tokens/new)

- set `Expiration`
- check `write:packages`

click `Generate token`, and copy the token `github_pat****` and use it as Password to login

### Login

:warning: Username, scope must be the same as github account name.

```
kuki --login --scope=@githubUsername --registry=https://npm.pkg.github.com
Username: githubUsername
Password: ghp_***
```

### Create a Private kuki Package

:warning: Must use the github acocunt name as the scope prefix(@github-name)

```
kuki --init
package name: (a-kuki-pkg-name) @githubUsername/a-kuki-pkg-name
...
```

### Publish the package

```
kuki --publish
```

### Check the Package on Github

https://github.com/githubUsername?tab=packages
