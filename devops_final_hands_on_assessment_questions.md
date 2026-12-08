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

    `git init`

2. What is the difference between the **working directory** and the **staging area**?

    The working directory holds your current files. The staging area holds the changes selected for the next commit.

3. Which command shows you modified, staged, and untracked files in your repo?

    `git status`

4. Write the command to stage a single file named `app.py` and commit it with the message `"add app"`.

    `git add app.py && git commit -m "add app"`

5. Which command shows the line-by-line changes you made to tracked files *before* staging them?

    `git diff`

6. How do you create a new branch named `feature-login` and switch to it in a single command?

    `git switch -c feature-login`

7. You are on `main` and want to bring in commits from `feature-login`. Which command do you run?

    `git merge feature-login`

8. What is the difference between `git fetch` and `git pull`?

    `git fetch` downloads remote commits. `git pull` fetches and integrates them into the current branch.

9. Why is `git revert` safer than `git reset --hard` on a shared branch like `main`?

    `git revert` adds a commit that undoes a change, preserving shared history. `git reset --hard` moves the branch tip and can discard local changes.

10. Which Git command helps you find the exact commit that introduced a bug by binary-searching through commit history?

    `git bisect`

---

## Section B: Terraform Core Workflow (10 Marks)
*All 10 questions focus on `terraform init`, `terraform fmt`, `terraform plan`, `terraform apply`, and `terraform destroy` (1 mark each).*

1. You clone a Terraform repo and immediately run `terraform plan`, but it fails with a missing provider plugin error. Which command did you forget to run first?

    `terraform init`

2. You already initialized your project last week, but today you added a new `kubernetes` provider block to `main.tf`. Which command must you re-run before planning?

    `terraform init`

3. Your team's `.tf` files have inconsistent indentation. Which command automatically rewrites them into standard canonical formatting?

    `terraform fmt`

4. True or False: Running `terraform fmt` checks whether your resource arguments and cloud credentials are valid.

    False. `terraform fmt` only formats the files.

5. You want to preview exactly which resources will be created, changed, or deleted **without** making any real changes. Which command do you run?

    `terraform plan`

6. Why is `terraform plan -out=tfplan` followed by `terraform apply tfplan` preferred in production over running `terraform apply` directly?

    Applying the saved plan runs the exact changes you reviewed. A direct apply creates a fresh plan.

7. You run `terraform apply` successfully. Immediately afterward, without editing any `.tf` files, you run `terraform apply` a second time. What happens to your infrastructure?

    If the infrastructure still matches the configuration, Terraform reports no changes and leaves it as is.

8. In a CI/CD pipeline, `terraform apply` and `terraform destroy` hang waiting for you to type `yes`. Which flag bypasses this interactive prompt?

    `-auto-approve`

9. How does `terraform destroy` know which real-world resources belong to your project and should be deleted?

    Terraform reads the current workspace’s state, which maps managed resources to their real-world IDs.

10. Before tearing down an environment, you want to preview the exact list of resources that will be deleted without actually deleting them yet. Which command do you run?

    `terraform plan -destroy`

---

## Section C: Docker Hands-On (30 Marks)

### Q1. Container Lifecycle & Logs (15 Marks)
1. Run an `nginx:alpine` container in detached mode named `exam-web`, mapping host port `8081` to container port `80`. *(5 marks)*

    ```sh
    docker run -d --name exam-web -p 127.0.0.1:8081:80 nginx:alpine
    ```

    Started the container in detached mode.

2. Verify the container is running and test it with `curl http://localhost:8081` (or your browser). *(5 mark)*

    ```sh
    docker ps --filter name=^/exam-web$
    curl -fsS --retry 5 --retry-connrefused http://localhost:8081
    ```

    The container was running and served the Nginx welcome page.

3. Display the last 5 lines of logs from `exam-web`. *(5 marks)*

    ```sh
    docker logs --tail 5 exam-web
    ```

    The final access log showed `GET / HTTP/1.1` with status `200`.

### Q2. Exec, Inspect & Cleanup (15 Marks)
1. Run a command inside the running `exam-web` container to print its hostname. *(5 marks)*

    ```sh
    docker exec exam-web hostname
    ```

    `a7af9af7de4c`

2. Use `docker inspect` to find the container's IP address. *(5 mark)*

    ```sh
    docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' exam-web
    ```

    `172.17.0.2`

3. Stop and remove `exam-web` cleanly. *(5 marks)*

    ```sh
    docker stop exam-web && docker rm exam-web
    ```

    Stopped and removed `exam-web`.

### Q3. Build & Run a Custom Image ( Excercise)
Create a directory `docker-exam` containing an `index.html` file with the text `Hello from DevOps Exam`.
1. Write a `Dockerfile` using `nginx:alpine` as the base image that copies `index.html` into `/usr/share/nginx/html/index.html` and exposes port `80`. *(4 marks)*

    ```sh
    mkdir docker-exam
    cd docker-exam
    printf '%s\n' 'Hello from DevOps Exam' > index.html
    cat > Dockerfile <<'EOF'
    FROM nginx:alpine
    COPY index.html /usr/share/nginx/html/index.html
    EXPOSE 80
    EOF
    ```

    Created both files in `docker-exam`.

2. Build the image with the tag `exam-site:v1`. *(3 marks)*

    ```sh
    docker build -t exam-site:v1 .
    ```

    Built `exam-site:v1`.

3. Run a container named `my-site` from `exam-site:v1` on host port `8082` and verify `curl http://localhost:8082` returns your custom text. *(3 marks)*

    ```sh
    docker run -d --name my-site -p 127.0.0.1:8082:80 exam-site:v1
    curl -fsS --retry 5 --retry-connrefused http://localhost:8082
    ```

    `Hello from DevOps Exam`

### Q4. Persistence & Container Networking (10 Marks)
1. Create a custom bridge network named `exam-net` and a named volume named `exam-vol`. *(2 marks)*

    ```sh
    docker network create --driver bridge exam-net
    docker volume create exam-vol
    ```

    Created both resources.

2. Start a `redis:alpine` container named `exam-redis` attached to `exam-net`, mounting `exam-vol` to `/data`. *(4 marks)*

    ```sh
    docker run -d --name exam-redis --network exam-net -v exam-vol:/data redis:alpine
    ```

    Started Redis with `exam-vol` mounted at `/data`.

3. Run a temporary `alpine` container on `exam-net` and verify it can reach `exam-redis` by name (e.g., `ping -c 2 exam-redis`). *(4 marks)*

    ```sh
    docker run --rm --network exam-net alpine ping -c 2 exam-redis
    ```

    Redis resolved by name. Both packets returned (0% loss).

---

## Section D: Kubernetes Hands-On (50 Marks)

### Q1. Namespaces & Pods (10 Marks)
1. Create a namespace named `exam-ns`. *(1 mark)*

    ```sh
    kubectl create namespace exam-ns
    ```

    Created `exam-ns`.

2. Inside `exam-ns`, create a Pod named `web-pod` running `nginx:alpine` with the label `app=web`. *(2 marks)*

    ```sh
    kubectl -n exam-ns run web-pod --image=nginx:alpine --labels=app=web
    ```

    Created `web-pod` with label `app=web`.

3. Verify the Pod is `Running` and display its internal IP address using `-o wide`. *(2 marks)*

    ```sh
    kubectl -n exam-ns wait --for=condition=Ready pod/web-pod --timeout=180s
    kubectl -n exam-ns get pod web-pod -o wide
    ```

    `web-pod` was Running at `10.244.0.5`.

### Q2. ConfigMaps & Environment Variables (10 Marks)
1. Create a ConfigMap named `app-config` in `exam-ns` with the key-value pair `APP_MODE=exam`. *(2 marks)*

    ```sh
    kubectl -n exam-ns create configmap app-config --from-literal=APP_MODE=exam
    ```

    Created `app-config`.

2. Create a Pod named `cfg-pod` using `busybox` (command: `sleep 3600`) that injects `APP_MODE` from `app-config` as an environment variable. *(2 marks)*

    ```sh
    kubectl apply -f - <<'EOF'
    apiVersion: v1
    kind: Pod
    metadata:
      name: cfg-pod
      namespace: exam-ns
    spec:
      containers:
      - name: cfg
        image: busybox
        command: ["sleep", "3600"]
        envFrom:
        - configMapRef:
            name: app-config
    EOF
    ```

    Created `cfg-pod` with its environment populated from the ConfigMap.

3. Run `kubectl exec` inside `cfg-pod` to print the value of `APP_MODE`. *(1 mark)*

    ```sh
    kubectl -n exam-ns wait --for=condition=Ready pod/cfg-pod --timeout=180s
    kubectl -n exam-ns exec cfg-pod -- printenv APP_MODE
    ```

    `exam`

### Q3. Deployments, Self-Healing & Scaling (10 Marks)
1. Create a Deployment named `showdown-web` in `exam-ns` using image `nginx:1.25-alpine` with `3` replicas. *(4 marks)*

    ```sh
    kubectl -n exam-ns create deployment showdown-web --image=nginx:1.25-alpine --replicas=3
    kubectl -n exam-ns rollout status deployment/showdown-web --timeout=180s
    ```

    All three replicas became available.

2. Delete one of the Pods manually and verify that Kubernetes automatically recreates a replacement Pod. *(3 marks)*

    ```sh
    kubectl -n exam-ns get pods -l app=showdown-web
    pod=$(kubectl -n exam-ns get pods -l app=showdown-web -o jsonpath='{.items[0].metadata.name}')
    kubectl -n exam-ns delete pod "$pod"
    kubectl -n exam-ns rollout status deployment/showdown-web --timeout=180s
    kubectl -n exam-ns get pods -l app=showdown-web
    ```

    Pod `showdown-web-5cd44bb687-rp2s7` replaced `showdown-web-5cd44bb687-ksv86`.

3. Scale `showdown-web` up to `5` replicas and verify all 5 Pods are `Running`. *(3 marks)*

    ```sh
    kubectl -n exam-ns scale deployment/showdown-web --replicas=5
    kubectl -n exam-ns rollout status deployment/showdown-web --timeout=180s
    kubectl -n exam-ns get pods -l app=showdown-web
    ```

    All five Pods showed `1/1` Ready and `Running`.

### Q4. Services & In-Cluster DNS (10 Marks)
1. Expose the `showdown-web` Deployment with a ClusterIP Service named `showdown-svc` on port `80` targeting container port `80`. *(4 marks)*

    ```sh
    kubectl -n exam-ns expose deployment showdown-web --name=showdown-svc --type=ClusterIP --port=80 --target-port=80
    ```

    Created `showdown-svc`.

2. Verify that the Service has active endpoints matching your Pod IPs (`kubectl get endpoints`). *(3 marks)*

    ```sh
    kubectl -n exam-ns get endpoints showdown-svc -o wide
    kubectl -n exam-ns get pods -l app=showdown-web -o wide
    ```

    The Service listed five endpoints on port 80, one per Pod.

3. Launch a temporary `curlimages/curl` or `busybox` Pod in `exam-ns` and fetch the page using the Service name `http://showdown-svc`. *(3 marks)*

    ```sh
    kubectl -n exam-ns run svc-test --image=busybox --restart=Never --rm -i --command -- wget -qO- http://showdown-svc
    ```

    The response included `<h1>Welcome to nginx!</h1>`.

### Q5. Rolling Update & Rollback (10 Marks)
1. Update the `showdown-web` Deployment image from `nginx:1.25-alpine` to `nginx:1.26-alpine`. *(3 marks)*

    ```sh
    kubectl -n exam-ns set image deployment/showdown-web nginx=nginx:1.26-alpine
    ```

    Updated the Deployment image.

2. Monitor the rollout status until complete and check the rollout history. *(3 marks)*

    ```sh
    kubectl -n exam-ns rollout status deployment/showdown-web --timeout=180s
    kubectl -n exam-ns rollout history deployment/showdown-web
    ```

    The rollout completed and the history listed revisions 1 and 2.

3. Roll back `showdown-web` to the previous revision and confirm the image is back to `nginx:1.25-alpine`. *(4 marks)*

    ```sh
    kubectl -n exam-ns rollout undo deployment/showdown-web
    kubectl -n exam-ns rollout status deployment/showdown-web --timeout=180s
    kubectl -n exam-ns get deployment showdown-web -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
    ```

    The rollback completed and the image was `nginx:1.25-alpine`.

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

    Save the manifest above as `broken.yaml`.

    ```sh
    kubectl apply -f broken.yaml
    kubectl -n exam-ns wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=ImagePullBackOff pod/broken-pod --timeout=180s
    kubectl -n exam-ns describe pod broken-pod
    kubectl -n exam-ns set image pod/broken-pod web=nginx:alpine
    kubectl -n exam-ns wait --for=condition=Ready pod/broken-pod --timeout=180s
    ```

    The nonexistent tag caused `ImagePullBackOff`. The corrected image pulled and the Pod became Ready.

2. Identify why `broken-svc` has no endpoints (`<none>`) and fix the selector so traffic routes to `broken-pod`. *(5 marks)*

    ```sh
    kubectl -n exam-ns get endpoints broken-svc
    kubectl -n exam-ns get pod broken-pod --show-labels
    kubectl -n exam-ns get svc broken-svc -o jsonpath='{.spec.selector}'
    kubectl -n exam-ns patch service broken-svc -p '{"spec":{"selector":{"app":"api-server"}}}'
    kubectl -n exam-ns wait --for=jsonpath='{.subsets[0].addresses[0].ip}' endpoints/broken-svc --timeout=60s
    kubectl -n exam-ns get endpoints broken-svc
    kubectl -n exam-ns run fix-test --image=busybox --restart=Never --rm -i --command -- wget -qO- http://broken-svc
    ```

    The selector `app=wrong-label` matched no Pod. Changing it to `app=api-server` produced endpoint `10.244.0.24:80`, and the Service returned the Nginx welcome page.
