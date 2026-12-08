# DevOps Final Hands-On Assessment
**Name:** Kartik | **RegNo.:** 2547128 | **Section:** A  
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
```bash
git init
```

2. What is the difference between the **working directory** and the **staging area**?
```text
The working directory is the folder containing your project files where you edit code.
The staging area (index) holds the snapshots of modified files you have marked with
`git add` to be included in your next commit.
```

3. Which command shows you modified, staged, and untracked files in your repo?
```bash
git status
```

4. Write the command to stage a single file named `app.py` and commit it with the message `"add app"`.
```bash
git add app.py && git commit -m "add app"
```

5. Which command shows the line-by-line changes you made to tracked files *before* staging them?
```bash
git diff
```

6. How do you create a new branch named `feature-login` and switch to it in a single command?
```bash
git checkout -b feature-login
```

7. You are on `main` and want to bring in commits from `feature-login`. Which command do you run?
```bash
git merge feature-login
```

8. What is the difference between `git fetch` and `git pull`?
```text
`git fetch` downloads new commits, branches, and tags from the remote repository
without modifying your local working files or current branch. `git pull` runs
`git fetch` followed by `git merge`, immediately updating your current branch.
```

9. Why is `git revert` safer than `git reset --hard` on a shared branch like `main`?
```text
`git revert` creates a new commit that undoes the changes from a previous commit,
preserving commit history. `git reset --hard` rewrites history and discards commits,
which causes conflicts and lost work for teammates on a shared branch.
```

10. Which Git command helps you find the exact commit that introduced a bug by binary-searching through commit history?
```bash
git bisect
```

---

## Section B: Terraform Core Workflow (10 Marks)
*All 10 questions focus on `terraform init`, `terraform fmt`, `terraform plan`, `terraform apply`, and `terraform destroy` (1 mark each).*

1. You clone a Terraform repo and immediately run `terraform plan`, but it fails with a missing provider plugin error. Which command did you forget to run first?
```bash
terraform init
```

2. You already initialized your project last week, but today you added a new `kubernetes` provider block to `main.tf`. Which command must you re-run before planning?
```bash
terraform init
```

3. Your team's `.tf` files have inconsistent indentation. Which command automatically rewrites them into standard canonical formatting?
```bash
terraform fmt
```

4. True or False: Running `terraform fmt` checks whether your resource arguments and cloud credentials are valid.
```text
False. `terraform fmt` only reformats `.tf` files into canonical style; it does not
validate resource arguments, syntax semantics, or cloud credentials.
```

5. You want to preview exactly which resources will be created, changed, or deleted **without** making any real changes. Which command do you run?
```bash
terraform plan
```

6. Why is `terraform plan -out=tfplan` followed by `terraform apply tfplan` preferred in production over running `terraform apply` directly?
```text
Saving the plan guarantees that the exact infrastructure changes you reviewed and
approved are the ones applied, preventing unexpected drift between planning and
applying.
```

7. You run `terraform apply` successfully. Immediately afterward, without editing any `.tf` files, you run `terraform apply` a second time. What happens to your infrastructure?
```text
No changes are made. Terraform compares the configuration against the state file and
real-world infrastructure, sees they already match, and reports:
"No changes. Your infrastructure matches the configuration."
```

8. In a CI/CD pipeline, `terraform apply` and `terraform destroy` hang waiting for you to type `yes`. Which flag bypasses this interactive prompt?
```bash
-auto-approve
```

9. How does `terraform destroy` know which real-world resources belong to your project and should be deleted?
```text
`terraform destroy` relies on the Terraform state file (`terraform.tfstate`), which
maps the resources defined in your configuration to their real-world resource IDs
and metadata.
```

10. Before tearing down an environment, you want to preview the exact list of resources that will be deleted without actually deleting them yet. Which command do you run?
```bash
terraform plan -destroy
```

---

## Section C: Docker Hands-On (30 Marks)

### Q1. Container Lifecycle & Logs (15 Marks)
1. Run an `nginx:alpine` container in detached mode named `exam-web`, mapping host port `8081` to container port `80`. *(5 marks)*
```bash
docker run -d --name exam-web -p 8081:80 nginx:alpine
```

2. Verify the container is running and test it with `curl http://localhost:8081` (or your browser). *(5 mark)*
```bash
docker ps
curl -i http://localhost:8081
```

3. Display the last 5 lines of logs from `exam-web`. *(5 marks)*
```bash
docker logs --tail 5 exam-web
```

### Q2. Exec, Inspect & Cleanup (15 Marks)
1. Run a command inside the running `exam-web` container to print its hostname. *(5 marks)*
```bash
docker exec exam-web hostname
```

2. Use `docker inspect` to find the container's IP address. *(5 mark)*
```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' exam-web
```

3. Stop and remove `exam-web` cleanly. *(5 marks)*
```bash
docker stop exam-web && docker rm -v exam-web
```

### Q3. Build & Run a Custom Image ( Excercise)
Create a directory `docker-exam` containing an `index.html` file with the text `Hello from DevOps Exam`.
1. Write a `Dockerfile` using `nginx:alpine` as the base image that copies `index.html` into `/usr/share/nginx/html/index.html` and exposes port `80`. *(4 marks)*
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

2. Build the image with the tag `exam-site:v1`. *(3 marks)*
```bash
mkdir -p docker-exam && cd docker-exam
echo "Hello from DevOps Exam" > index.html
docker build -t exam-site:v1 .
```

3. Run a container named `my-site` from `exam-site:v1` on host port `8082` and verify `curl http://localhost:8082` returns your custom text. *(3 marks)*
```bash
docker run -d --name my-site -p 8082:80 exam-site:v1
curl http://localhost:8082
```

### Q4. Persistence & Container Networking (10 Marks)
1. Create a custom bridge network named `exam-net` and a named volume named `exam-vol`. *(2 marks)*
```bash
docker network create exam-net
docker volume create exam-vol
```

2. Start a `redis:alpine` container named `exam-redis` attached to `exam-net`, mounting `exam-vol` to `/data`. *(4 marks)*
```bash
docker run -d --name exam-redis --network exam-net -v exam-vol:/data redis:alpine
```

3. Run a temporary `alpine` container on `exam-net` and verify it can reach `exam-redis` by name (e.g., `ping -c 2 exam-redis`). *(4 marks)*
```bash
docker run --rm --network exam-net alpine ping -c 2 exam-redis
```

---

## Section D: Kubernetes Hands-On (50 Marks)

### Q1. Namespaces & Pods (10 Marks)
1. Create a namespace named `exam-ns`. *(1 mark)*
```bash
kubectl create namespace exam-ns
```

2. Inside `exam-ns`, create a Pod named `web-pod` running `nginx:alpine` with the label `app=web`. *(2 marks)*
```bash
kubectl run web-pod --image=nginx:alpine -n exam-ns --labels="app=web"
```

3. Verify the Pod is `Running` and display its internal IP address using `-o wide`. *(2 marks)*
```bash
kubectl get pod web-pod -n exam-ns -o wide
```

### Q2. ConfigMaps & Environment Variables (10 Marks)
1. Create a ConfigMap named `app-config` in `exam-ns` with the key-value pair `APP_MODE=exam`. *(2 marks)*
```bash
kubectl create configmap app-config --from-literal=APP_MODE=exam -n exam-ns
```

2. Create a Pod named `cfg-pod` using `busybox` (command: `sleep 3600`) that injects `APP_MODE` from `app-config` as an environment variable. *(2 marks)*
```yaml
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
```

3. Run `kubectl exec` inside `cfg-pod` to print the value of `APP_MODE`. *(1 mark)*
```bash
kubectl exec cfg-pod -n exam-ns -- printenv APP_MODE
```

### Q3. Deployments, Self-Healing & Scaling (10 Marks)
1. Create a Deployment named `showdown-web` in `exam-ns` using image `nginx:1.25-alpine` with `3` replicas. *(4 marks)*
```bash
kubectl create deployment showdown-web --image=nginx:1.25-alpine --replicas=3 -n exam-ns
```

2. Delete one of the Pods manually and verify that Kubernetes automatically recreates a replacement Pod. *(3 marks)*
```bash
kubectl delete pod <pod-name> -n exam-ns
kubectl get pods -n exam-ns -l app=showdown-web
```

3. Scale `showdown-web` up to `5` replicas and verify all 5 Pods are `Running`. *(3 marks)*
```bash
kubectl scale deployment showdown-web --replicas=5 -n exam-ns
kubectl get pods -n exam-ns -l app=showdown-web
```

### Q4. Services & In-Cluster DNS (10 Marks)
1. Expose the `showdown-web` Deployment with a ClusterIP Service named `showdown-svc` on port `80` targeting container port `80`. *(4 marks)*
```bash
kubectl expose deployment showdown-web --name=showdown-svc --port=80 --target-port=80 --type=ClusterIP -n exam-ns
```

2. Verify that the Service has active endpoints matching your Pod IPs (`kubectl get endpoints`). *(3 marks)*
```bash
kubectl get endpoints showdown-svc -n exam-ns
kubectl get pods -n exam-ns -l app=showdown-web -o wide
```

3. Launch a temporary `curlimages/curl` or `busybox` Pod in `exam-ns` and fetch the page using the Service name `http://showdown-svc`. *(3 marks)*
```bash
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -n exam-ns -- curl -s http://showdown-svc
```

### Q5. Rolling Update & Rollback (10 Marks)
1. Update the `showdown-web` Deployment image from `nginx:1.25-alpine` to `nginx:1.26-alpine`. *(3 marks)*
```bash
kubectl set image deployment/showdown-web nginx=nginx:1.26-alpine -n exam-ns
```

2. Monitor the rollout status until complete and check the rollout history. *(3 marks)*
```bash
kubectl rollout status deployment/showdown-web -n exam-ns
kubectl rollout history deployment/showdown-web -n exam-ns
```

3. Roll back `showdown-web` to the previous revision and confirm the image is back to `nginx:1.25-alpine`. *(4 marks)*
```bash
kubectl rollout undo deployment/showdown-web -n exam-ns
kubectl describe deployment showdown-web -n exam-ns | grep Image
```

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
```text
Issue: `broken-pod` fails with `ImagePullBackOff` / `ErrImagePull` because
`nginx:does-not-exist` is not a valid container image tag.
```
```bash
kubectl describe pod broken-pod -n exam-ns
kubectl set image pod/broken-pod web=nginx:alpine -n exam-ns
```

2. Identify why `broken-svc` has no endpoints (`<none>`) and fix the selector so traffic routes to `broken-pod`. *(5 marks)*
```text
Issue: `broken-svc` has no endpoints because its selector (`app: wrong-label`) does
not match `broken-pod`'s label (`app: api-server`).
```
```bash
kubectl patch svc broken-svc -n exam-ns -p '{"spec":{"selector":{"app":"api-server"}}}'
kubectl get endpoints broken-svc -n exam-ns
```
