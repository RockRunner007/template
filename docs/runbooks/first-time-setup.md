# First-Time Setup

Gets a new developer from nothing to a running app. Replace the blanks with your project's real commands, then have someone new follow it.

## 1. Install the tools

| Tool | Version | Why |
|------|---------|-----|
| Git | Any recent | Source control |
| _Language runtime_ | _fill in_ | _Run the app_ |
| _Database or containers_ | _fill in_ | _Local services_ |

## 2. Get the code

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
```

## 3. Configure

List the settings the app needs, and where to get each value. Use your team's secret manager. If you keep settings in a local `.env` file, never commit it; Git already ignores it.

| Setting | Where to get it |
|---------|-----------------|
| _fill in_ | _fill in_ |

## 4. Install, run and test

| Task | Command | You should see |
|------|---------|----------------|
| Install dependencies | _add_ | _add_ |
| Start local services | _add_ | _add_ |
| Set up the database | _add_ | _add_ |
| Start the app | _add_ | _add_ |
| Run the tests | _add_ | All tests pass |
| Check formatting | _add_ | No errors |

## 5. Make a first change

1. Create a branch: `git switch -c {username}/{feature}`
2. Make the change and run the tests.
3. Commit, push and open a pull request.
4. Respond to the review, then merge once it's approved and checks pass.

## If something goes wrong

| Problem | Try |
|---------|-----|
| Port already in use | Find it with `lsof -i :PORT`, then stop that process or use another port |
| Can't connect to the database | Check that it's running and the connection setting is correct |
| Tests fail on a clean checkout | Reinstall dependencies, reset the test database, then check that `main` passes in CI |
| Missing setting | Compare your settings with the table in step 3 |

Add new problems here as people hit them.

## Done when

- [ ] The app runs locally
- [ ] All tests pass
- [ ] You have opened a pull request

Next, read [CONTRIBUTING](../../CONTRIBUTING.md) and [how specs work](../../specs/readme.md).
