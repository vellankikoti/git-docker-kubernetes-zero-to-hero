# DevOps Final Hands-On Assessment
**Course:** Git, Docker & Kubernetes: Zero to Hero  
**Duration:** 60 Minutes | **Total Marks:** 100  

| Section | Topic | Format | Marks | Suggested Time |
| :--- | :--- | :--- | :---: | :---: |
| **Section A** | Git Fundamentals | 10 Short Theory / Command Qs (1 mark each) | 10 | 5 mins |
| **Section B** | Terraform Core Workflow | 10 Scenario-Based Theory Qs (1 mark each) | 10 | 5 mins |
| **Section C** | Docker Hands-On | 2 × 5 Marks + 2 × 10 Marks | 30 | 15 mins |
| **Section D** | Kubernetes Hands-On | 2 × 5 Marks + 4 × 10 Marks | 50 | 35 mins |

**Instructions:**
- Write exact commands and brief outputs where asked.
- For Sections C and D, run every command in your terminal (Docker Desktop / `kind` / `minikube` / Killercoda) and record the commands used.

---

## Section A: Git Fundamentals (10 Marks)
*Answer each question in one line or with the exact Git command (1 mark each).*

1. Which command initializes a brand-new Git repository in your current directory? 
git init

2. What is the difference between the **working directory** and the **staging area**?
working directory is the local directory with active changes
staging area is an intermediatory space that contains all the files with changes for orgnisation and review before commiting it

3. Which command shows you modified, staged, and untracked files in your repo?
git status

4. Write the command to stage a single file named `app.py` and commit it with the message `"add app"`.
git add app.py
git commit -m "add app"

5. Which command shows the line-by-line changes you made to tracked files *before* staging them?
git diff

6. How do you create a new branch named `feature-login` and switch to it in a single command?
git switch -c feature-login/ git checkout -b feature-login

7. You are on `main` and want to bring in commits from `feature-login`. Which command do you run?
git merge feature-login

8. What is the difference between `git fetch` and `git pull`?
git fetch - reads the changes from remote repo with respect to the status of the local repo
git pull fetches the updates in remote repo and merges with the current local repo

9. Why is `git revert` safer than `git reset --hard` on a shared branch like `main`?
git revert preserves commit history by creating a new commit with undone previous changes (changes traceable)
git reset --hard deletes commits and rewrites history

10. Which Git command helps you find the exact commit that introduced a bug by binary-searching through commit history?
git bisect

---

## Section B: Terraform Core Workflow (10 Marks)

*All 10 questions focus on `terraform init`, `terraform fmt`, `terraform plan`, `terraform apply`, and `terraform destroy` (1 mark each).*

1. You clone a Terraform repo and immediately run `terraform plan`, but it fails with a missing provider plugin error. Which command did you forget to run first?
terraform init

2. You already initialized your project last week, but today you added a new `kubernetes` provider block to `main.tf`. Which command must you re-run before planning?
terraform init 

3. Your team's `.tf` files have inconsistent indentation. Which command automatically rewrites them into standard canonical formatting?
terraform fmt

4. True or False: Running `terraform fmt` checks whether your resource arguments and cloud credentials are valid.
False

5. You want to preview exactly which resources will be created, changed, or deleted without making any real changes. Which command do you run?
terraform plan

6. Why is `terraform plan -out=tfplan` followed by `terraform apply tfplan` preferred in production over running `terraform apply` directly?
It saves the reviewed execution plan into a file (tfplan). Applying that saved plan ensures Terraform executes the exact changes that were reviewed and approved, rather than generating a potentially different plan.

7. You run `terraform apply` successfully. Immediately afterward, without editing any `.tf` files, you run `terraform apply` a second time. What happens to your infrastructure?
No infrastructure changes are made.
Terraform detects that the actual infrastructure already matches the desired configuration and reports that there are no changes to apply. This is called idempotency.

8. In a CI/CD pipeline, `terraform apply` and `terraform destroy` hang waiting for you to type `yes`. Which flag bypasses this interactive prompt?
auto-approve

9. How does `terraform destroy` know which real-world resources belong to your project and should be deleted?
Terraform uses its state file (terraform.tfstate) to track the resources it manages, including their IDs and attributes. It uses this state to identify which resources should be destroyed.

10. Before tearing down an environment, you want to preview the exact list of resources that will be deleted without actually deleting them yet. Which command do you run?
terraform plan -destroy

---

## Section C: Docker Hands-On (30 Marks)

### Q1. Container Lifecycle & Logs (5 Marks)
1. Run an `nginx:alpine` container in detached mode named `exam-web`, mapping host port `8081` to container port `80`. *(2 marks)*
docker run -d --name exam-web -p 8081:80 nginx:alpine
<img width="664" height="224" alt="image" src="https://github.com/user-attachments/assets/2a752d55-7d3f-4fa1-a792-4b4b46bdfc54" />
<img width="755" height="124" alt="image" src="https://github.com/user-attachments/assets/5182943a-7033-4fde-a1b8-3591200c3b0b" />

2. Verify the container is running and test it with `curl http://localhost:8081` (or your browser). *(1 mark)*
<img width="680" height="312" alt="image" src="https://github.com/user-attachments/assets/9e07f852-3be3-4130-816c-558bbb04a918" />
<img width="947" height="343" alt="image" src="https://github.com/user-attachments/assets/783528e1-fdfc-4c99-b4a1-ede95491ccfe" />


3. Display the last 5 lines of logs from `exam-web`. *(2 marks)*
<img width="679" height="166" alt="image" src="https://github.com/user-attachments/assets/d02b96b9-d4a8-4348-bd5d-10093ad61203" />


### Q2. Exec, Inspect & Cleanup (5 Marks)
1. Run a command inside the running `exam-web` container to print its hostname. *(2 marks)*
<img width="617" height="30" alt="image" src="https://github.com/user-attachments/assets/f01f79fb-468f-463d-b7bf-36ce3bbbfcd0" />

2. Use `docker inspect` to find the container's IP address. *(1 mark)*
<img width="666" height="286" alt="image" src="https://github.com/user-attachments/assets/e10b3aa8-5703-47c0-9d7c-835a7d63771b" />
<img width="509" height="149" alt="image" src="https://github.com/user-attachments/assets/f72b0213-403a-4421-965c-009526615fdb" />

3. Stop and remove `exam-web` cleanly. *(2 marks)*
<img width="590" height="35" alt="image" src="https://github.com/user-attachments/assets/58f4f4b0-50d7-4fbd-b4c1-795de8ca7961" />


### Q3. Build & Run a Custom Image ( Excercise)
Create a directory `docker-exam` containing an `index.html` file with the text `Hello from DevOps Exam`.
1. Write a `Dockerfile` using `nginx:alpine` as the base image that copies `index.html` into `/usr/share/nginx/html/index.html` and exposes port `80`. *(4 marks)*
<img width="515" height="222" alt="image" src="https://github.com/user-attachments/assets/10b96688-61db-4c80-9572-a9e54ae26007" />

2. Build the image with the tag `exam-site:v1`. *(3 marks)*
<img width="676" height="155" alt="image" src="https://github.com/user-attachments/assets/c58cdea3-36b8-4863-916c-70ce1daca5fb" />

3. Run a container named `my-site` from `exam-site:v1` on host port `8082` and verify `curl http://localhost:8082` returns your custom text. *(3 marks)*
<img width="680" height="38" alt="image" src="https://github.com/user-attachments/assets/b6c14624-517e-4077-a30e-589b6632652b" />
<img width="638" height="362" alt="image" src="https://github.com/user-attachments/assets/b5bf319f-a04d-4a25-b358-95131f6ee6f5" />



### Q4. Persistence & Container Networking (10 Marks)
1. Create a custom bridge network named `exam-net` and a named volume named `exam-vol`. *(2 marks)*
<img width="574" height="83" alt="image" src="https://github.com/user-attachments/assets/bc775d7e-be25-4bf6-8dbd-58a043cae02d" />

2. Start a `redis:alpine` container named `exam-redis` attached to `exam-net`, mounting `exam-vol` to `/data`. *(4 marks)*
<img width="673" height="192" alt="image" src="https://github.com/user-attachments/assets/b68925bb-b65e-4f69-b94a-50650f6ad4ba" />


3. Run a temporary `alpine` container on `exam-net` and verify it can reach `exam-redis` by name (e.g., `ping -c 2 exam-redis`). *(4 marks)*
<img width="671" height="226" alt="image" src="https://github.com/user-attachments/assets/3f008e2a-c0d3-4779-9660-f8c9d612611b" />


---

## Section D: Kubernetes Hands-On (50 Marks)

### Q1. Namespaces & Pods (10 Marks)
1. Create a namespace named `exam-ns`. *(1 mark)*
<img width="643" height="39" alt="image" src="https://github.com/user-attachments/assets/af206e0f-d4c3-4323-9167-424cc3e8b7d2" />

2. Inside `exam-ns`, create a Pod named `web-pod` running `nginx:alpine` with the label `app=web`. *(2 marks)*
<img width="670" height="40" alt="image" src="https://github.com/user-attachments/assets/0bc6ce54-0ba8-4e08-9358-b02028812f21" />

3. Verify the Pod is `Running` and display its internal IP address using `-o wide`. *(2 marks)*
<img width="651" height="55" alt="image" src="https://github.com/user-attachments/assets/c93df5e4-fdb1-4d2c-9c33-d55699e2bdd3" />


### Q2. ConfigMaps & Environment Variables (10 Marks)
1. Create a ConfigMap named `app-config` in `exam-ns` with the key-value pair `APP_MODE=exam`. *(2 marks)*
<img width="677" height="42" alt="image" src="https://github.com/user-attachments/assets/50b2fab9-dcf4-4657-a37f-a602593da646" />

2. Create a Pod named `cfg-pod` using `busybox` (command: `sleep 3600`) that injects `APP_MODE` from `app-config` as an environment variable. *(2 marks)*

apiVersion: v1
kind: Pod

metadata:
  name: cfg-pod
  namespace: exam-ns

spec:
  containers:
    - name: busybox
      image: busybox
      command: ["sleep", "3600"]

      env:
        - name: APP_MODE
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_MODE

<img width="648" height="29" alt="image" src="https://github.com/user-attachments/assets/88c9b3fc-c954-4582-8791-0e51d77e31b5" />

3. Run `kubectl exec` inside `cfg-pod` to print the value of `APP_MODE`. *(1 mark)*
<img width="674" height="34" alt="image" src="https://github.com/user-attachments/assets/9d8042e7-ef07-4a0f-a422-775a7b2a9878" />


### Q3. Deployments, Self-Healing & Scaling (10 Marks)
1. Create a Deployment named `showdown-web` in `exam-ns` using image `nginx:1.25-alpine` with `3` replicas. *(4 marks)*
<img width="686" height="48" alt="image" src="https://github.com/user-attachments/assets/c9dfbd94-66cb-4220-bda0-9d265fb185fa" />
<img width="616" height="95" alt="image" src="https://github.com/user-attachments/assets/44648637-cd7c-4b36-a160-2fbe821a6dda" />

2. Delete one of the Pods manually and verify that Kubernetes automatically recreates a replacement Pod. *(3 marks)*
<img width="680" height="43" alt="image" src="https://github.com/user-attachments/assets/d4398849-2f90-4224-af5d-8d2c6d14ff76" />
<img width="613" height="111" alt="image" src="https://github.com/user-attachments/assets/49fd9734-7264-4eaa-9670-dd53c08fb15e" />

3. Scale `showdown-web` up to `5` replicas and verify all 5 Pods are `Running`. *(3 marks)*
<img width="677" height="180" alt="image" src="https://github.com/user-attachments/assets/d4444690-6136-401d-9f43-10c339909e5e" />


### Q4. Services & In-Cluster DNS (10 Marks)
1. Expose the `showdown-web` Deployment with a ClusterIP Service named `showdown-svc` on port `80` targeting container port `80`. *(4 marks)*
2. Verify that the Service has active endpoints matching your Pod IPs (`kubectl get endpoints`). *(3 marks)*
3. Launch a temporary `curlimages/curl` or `busybox` Pod in `exam-ns` and fetch the page using the Service name `http://showdown-svc`. *(3 marks)*

### Q5. Rolling Update & Rollback (10 Marks)
1. Update the `showdown-web` Deployment image from `nginx:1.25-alpine` to `nginx:1.26-alpine`. *(3 marks)*
2. Monitor the rollout status until complete and check the rollout history. *(3 marks)*
3. Roll back `showdown-web` to the previous revision and confirm the image is back to `nginx:1.25-alpine`. *(4 marks)*

### Q6. Troubleshooting: Break & Fix ( Excercise)
Apply the broken manifest below in `exam-ns`, then diagnose and fix **both** issues:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken-pod
  namespace: exam-ns
  labels:
    app: api-server
spec:
  containers:
    - name: web
      image: nginx:does-not-exist
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: broken-svc
  namespace: exam-ns
spec:
  selector:
    app: wrong-label
  ports:
    - port: 80
      targetPort: 80
```

1. Identify why `broken-pod` fails to start and fix the image to `nginx:alpine`. *(5 marks)*
2. Identify why `broken-svc` has no endpoints (`<none>`) and fix the selector so traffic routes to `broken-pod`. *(5 marks)*
