Locally, create a new branch
```sh
git checkout -b test-branch
```

Do your stuff then stage and commit
```sh
git add *
git commit -m "your message"
```

When you're done, pull main branch locally
```sh
git pull origin main
```

Resolve conflicts if needed, stage and commit, then push to remote
```sh
git add *
git commit -m "your message"
git push origin test-branch
```

In GitHub, create a new pull request then merge it into main branch