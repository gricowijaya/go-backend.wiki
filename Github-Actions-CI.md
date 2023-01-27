Now let's create the github actions CI to implement the continous integration in github. In github we can have workflow that have jobs to run automated process. There are a few components to be remembered.    

Workflow: set of jobs
Jobs: set of step or instruction
Step: step that perform an action
Action: standalone command
Runner: server that runs the jobs

Now let's create the github workflow for automated test.

```bash
mkdir -p .github/workflows;
touch .github/workflows/ci.yaml;
```

inside the `.github/workflows/ci.yaml` we can put the code just like this.

```yaml
# This workflow will build a golang project
# For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-go

name: ci-test

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      image: postgres:14.1-alpine
      env:
        POSTGRES_USER: postgres
        POSTGRES_PASSWORD: password
        POSTGRES_DB: user_golang
      ports:
        - 5000:5432
      options:
        --health-cmd pg_isready
        --health-interval 10s
        --health-timeout 5s
        --health-retries 5
    steps:
    - name: Check out code into go module repo
      uses: actions/checkout@v3

    - name: run migration 
      uses: make migrations

    - name: Set up Go
      uses: actions/setup-go@v3
      with:
        go-version: 1.19
      id: go

    - name: Test
      run: make test 
```

Here's the demo on github actions

![push-into-github-actions](./media/gif/push-into-github-actions.gif)

After that the setup will be failed because we don't have the make program file in the runner so we can try to create the script for that. Refer to this documentation and there you can see that the migration can be curled in the runner https://github.com/golang-migrate/migrate/tree/master/cmd/migrate

```bash
curl -L https://github.com/golang-migrate/migrate/releases/download/$version/migrate.$platform-amd64.tar.gz | tar xvz
```

we can add the script for installing the golang-migrate before the run migrations scripts

```yaml
...

    steps:
    - name: Check out code into go module repo
      uses: actions/checkout@v3

    - name: install golang-migrate 
      run: | 
        curl -L https://github.com/golang-migrate/migrate/releases/download/$version/migrate.$platform-amd64.tar.gz | tar xvz
        sudo mv migrate.linux-amd64 /usr/bin/migrate
        which migrate


    - name: run migration 
      run: make migrateup
...
```

Now let's commit again and check the github actions. 

![fixing-github-actions](./media/gif/fixing-github-actions.gif)
