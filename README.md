# Jenkins Manual Pipeline Using Freestyle Jobs

## 1. Project Overview

This project shows how to create a manual Jenkins pipeline using four Freestyle jobs.

Instead of writing a Jenkins Pipeline script, we create four separate jobs and connect them using Jenkins build triggers.

**Pipeline Flow:**

`pull → build → test → deploy`

Only the `pull` job is started manually. The other jobs start automatically, one after another.

## 2. Requirements

- AWS EC2 instance
- Jenkins installed and running
- Jenkins admin login access
- Browser access to the Jenkins dashboard

## 3. Create Jenkins Jobs

We created four separate Freestyle projects in Jenkins.

| Job Name | Purpose                          | Shell Command                                         |
| -------- | -------------------------------- | ----------------------------------------------------- |
| `pull`   | Simulates pulling source code    | `echo "Code pulled successfully"`                     |
| `build`  | Simulates an application build   | `echo "Application build completed successfully"`     |
| `test`   | Simulates application testing    | `echo "Application testing completed successfully"`   |
| `deploy` | Simulates application deployment | `echo "Application deployed successfully"`            |

### Step 1: Create the pull Job

1. Open the Jenkins Dashboard.
2. Click **New Item**.
3. Enter the name `pull`.
4. Select **Freestyle project**.
5. Click **OK**.
6. Go to **Build Steps**.
7. Select **Add build step → Execute shell**.
8. Add this command:

   ```bash
   echo "Code pulled successfully"
   ```

9. Click **Save**.

### Step 2: Create the build Job

Create another Freestyle project named `build` (follow steps 1–7 above).

Under **Build Steps → Execute shell**, add:

```bash
echo "Application build completed successfully"
```

Click **Save**.

### Step 3: Create the test Job

Create another Freestyle project named `test`.

Under **Build Steps → Execute shell**, add:

```bash
echo "Application testing completed successfully"
```

Click **Save**.

### Step 4: Create the deploy Job

Create another Freestyle project named `deploy`.

Under **Build Steps → Execute shell**, add:

```bash
echo "Application deployed successfully"
```

Click **Save**.

## 4. Connect the Jobs

Now connect the four jobs using Jenkins Build Triggers. Each job watches the job before it.

### Connect pull to build

1. Open the `build` job.
2. Click **Configure**.
3. Go to **Build Triggers**.
4. Select **Build after other projects are built**.
5. In **Projects to watch**, enter:

   ```text
   pull
   ```

6. Click **Save**.

### Connect build to test

1. Open the `test` job.
2. Click **Configure**.
3. Go to **Build Triggers**.
4. Select **Build after other projects are built**.
5. In **Projects to watch**, enter:

   ```text
   build
   ```

6. Click **Save**.

### Connect test to deploy

1. Open the `deploy` job.
2. Click **Configure**.
3. Go to **Build Triggers**.
4. Select **Build after other projects are built**.
5. In **Projects to watch**, enter:

   ```text
   test
   ```

6. Click **Save**.

### Final Job Connection

| Job      | Trigger                         |
| -------- | ------------------------------- |
| `pull`   | Started manually (Build Now)    |
| `build`  | Runs after `pull` is built      |
| `test`   | Runs after `build` is built     |
| `deploy` | Runs after `test` is built      |

```text
pull
  |
  v
build
  |
  v
test
  |
  v
deploy
```

## 5. Run the Pipeline

After connecting all four jobs:

1. Open the Jenkins Dashboard.
2. Find the `pull` job.
3. Click **Build Now**.
4. Wait for the `pull` job to finish.
5. Jenkins automatically starts the `build` job.
6. After `build` finishes, `test` runs automatically.
7. After `test` finishes, `deploy` runs automatically.

Only the `pull` job needs to be started manually.

## 6. Check the Console Output

To check the execution log:

1. Open the `deploy` job.
2. Open **Build History**.
3. Select build `#1`.
4. Click **Console Output**.

The Console Output shows the full upstream chain:

- `pull` was started manually by the user.
- `build` was started by `pull`.
- `test` was started by `build`.
- `deploy` was started by `test`.

The end of the output should show:

```text
Application deployed successfully
Finished: SUCCESS
```

## 7. Final Result

All four Jenkins Freestyle jobs ran successfully.

| Job      | Build Number | Result  |
| -------- | ------------ | ------- |
| `pull`   | #1           | SUCCESS |
| `build`  | #1           | SUCCESS |
| `test`   | #1           | SUCCESS |
| `deploy` | #1           | SUCCESS |

### Jenkins Dashboard

The dashboard shows `pull`, `build`, `test` and `deploy` with a successful build `#1`.

![Jenkins Dashboard](screenshots/01-jenkins-dashboard.png)

### Console Output of the deploy Job

The Console Output of `deploy` build `#1` shows the full chain from `pull` to `deploy` and ends with `Finished: SUCCESS`.

![Complete Pipeline Execution](screenshots/02-complete-pipeline-execution.png)

## 8. Conclusion

In this practical, we created a manual Jenkins pipeline using four Freestyle jobs.

We connected the jobs using the **Build after other projects are built** option.

We started only the `pull` job manually. The other jobs ran automatically in order.

**Note:** This is a basic pipeline demonstration. Each job only runs an `echo` command to simulate the pull, build, test and deploy stages. No real application is pulled, built, tested or deployed.
