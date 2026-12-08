Section A: Git Fundamentals

Q1. Which command initializes a brand-new Git repository in your current directory?
Ans 1. git init

Q2. What is the difference between the working directory and the staging area?
Ans 2. Working dir holds current files which also can be edited. Staging area holds files whose changes are staged to be committed and pushed to github.

Q3. Which command shows you modified, staged, and untracked files in your repo?
Ans 3. git status

Q4. Write the command to stage a single file named app.py and commit it with the message "add app".
Ans 4.  git add "app.py"
        git commit -m "add app"

Q5. Which command shows the line-by-line changes you made to tracked files before staging them?
Ans 5. git diff

Q6. How do you create a new branch named feature-login and switch to it in a single command?
Ans 6. git checkout -b feature-login

Q7. You are on main and want to bring in commits from feature-login. Which command do you run?
Ans 7. git pull origin feature-login

Q8. What is the difference between git fetch and git pull?
Ans 8. git fetch is used to fetch the achnges from origin to local whereas git pull fetches those changes as well as merges them in one command, if there is no merge conflict.

Q9. Why is git revert safer than git reset --hard on a shared branch like main?
Ans 9. git revert creates a new commit which has the previous changes removed. This commit can be used as a safety net incase the revert has to be reverted or that old code has to be referred. git reset --hard removed the changes entirely. This cannot be reverted once done.

Q10. Which Git command helps you find the exact commit that introduced a bug by binary-searching through commit history?
Ans 10. 


Section B: Terraform Core Workflow

Q1. You clone a Terraform repo and immediately run terraform plan, but it fails with a missing provider plugin error. Which command did you forget to run first?
Ans 1. terraform init

Q2. You already initialized your project last week, but today you added a new kubernetes provider block to main.tf. Which command must you re-run before planning?
Ans 2. terraform init

Q3. Your team's .tf files have inconsistent indentation. Which command automatically rewrites them into standard canonical formatting?
Ans 3. terraform fmt

Q4. True or False: Running terraform fmt checks whether your resource arguments and cloud credentials are valid.
Ans 4. false

Q5. You want to preview exactly which resources will be created, changed, or deleted without making any real changes. Which command do you run?
Ans 5. terraform plan

Q6. Why is terraform plan -out=tfplan followed by terraform apply tfplan preferred in production over running terraform apply directly?
Ans 6. To save the execution plan so the reviewed plan can be applied without generating a new one.

Q7. You run terraform apply successfully. Immediately afterward, without editing any .tf files, you run terraform apply a second time. What happens to your infrastructure?
Ans 7. Terraform reports that no changes are needed.

Q8. In a CI/CD pipeline, terraform apply and terraform destroy hang waiting for you to type yes. Which flag bypasses this interactive prompt?
Ans 8. 

Q9. How does terraform destroy know which real-world resources belong to your project and should be deleted?
Ans 9. Using the terraform.tfstate file

Q10. Before tearing down an environment, you want to preview the exact list of resources that will be deleted without actually deleting them yet. Which command do you run?
Ans 10. terraform plan -destroy


Section C: Docker Hands-On

Q1. Container Lifecycle & Logs

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> docker run -d --name exam-web -p 8081:80 nginx:alpine
6bc98f2c9095a8d3355238c8137ee7b4d2fb15b65df75bee11e8b12c857d8428

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS                                     NAMES
6bc98f2c9095   nginx:alpine   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   exam-web

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> curl http://localhost:8081


StatusCode        : 200
StatusDescription : OK
Content           : <!DOCTYPE html>

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> docker logs --tail 5 exam-web                                                                       
2026/12/08 05:10:11 [notice] 1#1: start worker process 34
2026/12/08 05:10:11 [notice] 1#1: start worker process 35
2026/12/08 05:10:11 [notice] 1#1: start worker process 36
2026/12/08 05:10:11 [notice] 1#1: start worker process 37
172.17.0.1 - - [08/Dec/2026:05:12:19 +0000] "GET / HTTP/1.1" 200 896 "-" "Mozilla/5.0 (Windows NT; Windows NT 10.0; en-IN) WindowsPowerShell/5.1.19041.6456" "-"


Q2. Exec, Inspect & Cleanup

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> docker exec exam-web hostname
6bc98f2c9095

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> docker inspect -f '{{range 
.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' exam-web
172.17.0.2

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> docker stop exam-web
>> docker rm exam-web
exam-web
exam-web

Q3. Build & Run a Custom Image

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero> mkdir docker-exam
>> cd docker-exam


    Directory: C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero


Mode                 LastWriteTime         Length Name                                              
----                 -------------         ------ ----                                              
d-----        08-12-2026     10:44                docker-exam   

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> echo "Hello from DevOps MiniExam" > index.html  

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> @"
>> FROM nginx:alpine
>> 
>> COPY index.html /usr/share/nginx/html/index.html
>> 
>> EXPOSE 80
>> "@ | Set-Content Dockerfile

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> docker build -t exam-site:v1 .
[+] Building 0.5s (7/7) FINISHED  

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> docker run -d --name my-site -p 8082:80 exam-site:v1
ddef428d142b7cd8e5e821f7c28e52d70482ddf91d7fe81f901c1d7cbacda12f

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> curl http://localhost:8082                                                           
                     
                                                   
StatusCode        : 200
StatusDescription : OK

Q4. Persistence & Container Networking

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> docker network 
create exam-net
497fe7ab715e74e713f7bbbc2648d53876cb58c8794cc1965bb578b85a13893e

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> docker volume create exam-vol
exam-vol

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> docker run -d --name exam-redis --network exam-net redis
Unable to find image 'redis:latest' locally
latest: Pulling from library/redis
bb1a135ce870: Pull complete 

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> docker run --rm --network exam-net alpine ping -c 2 exam-redis
Unable to find image 'alpine:latest' locally
latest: Pulling from library/alpine
916b0eb93fde: Pull complete 
06dcde07a92d: Download complete 

Section D: Kubernetes Hands-On

Q1. Namespaces & Pods

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl create 
namespace exam-ns
namespace/exam-ns created

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl run web-pod --image=nginx:alpine --restart=Never --labels="app=web" -n exam-ns
pod/web-pod created

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get pods -n exam-ns
NAME      READY   STATUS    RESTARTS   AGE
web-pod   1/1     Running   0          27s

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get pods -n exam-ns -o wide
NAME      READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
web-pod   1/1     Running   0          49s   10.244.0.18   minikube   <none>           <none>

Q2. ConfigMaps & Environment Variables

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl create 
configmap app-config --from-literal=APP_MODE=exam -n exam-ns
configmap/app-config created

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get configmaps -n exam-ns
NAME               DATA   AGE
app-config         1      18s
kube-root-ca.crt   1      2m11s

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> @"
>> apiVersion: v1
>> kind: Pod
>> metadata:
>>   name: cfg-pod
>> spec:
>>   containers:
>>   - name: busybox
>>     image: busybox
>>     command: ["sleep", "3600"]
>>     env:
>>     - name: APP_MODE
>>       valueFrom:
>>         configMapKeyRef:
>>           name: app-config
>>           key: APP_MODE
>> "@ | Set-Content cfg-pod.yaml
>> 
>> kubectl apply -f cfg-pod.yaml
pod/cfg-pod created

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl exec -n exam-ns cfg-pod -- printenv APP_MODE
exam

Q3. Deployments, Self-Healing & Scaling

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl create 
deployment showdown-web --image=nginx:1.25-alpine --replicas=3 -n exam-ns
deployment.apps/showdown-web created

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl delete pod (kubectl get pods -n exam-ns -l app=showdown-web -o jsonpath='{.items[0].metadata.name}') -n exam-ns
pod "showdown-web-75f98f6c48-9zhrp" deleted from exam-ns namespace

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl scale deployment showdown-web --replicas=5 -n exam-ns
deployment.apps/showdown-web scaled

Q4. Services & In-Cluster DNS

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl expose 
deployment showdown-web --name=showdown-svc --port=80 --target-port=80 --type=ClusterIP -n exam-ns
service/showdown-svc exposed

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get services -n exam-ns
NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
showdown-svc   ClusterIP   10.104.71.119   <none>        80/TCP    15s

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl run curl-test --image=curlimages/curl --restart=Never -n exam-ns --command -- sleep 3600
pod/curl-test created

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl exec -n exam-ns curl-test -- curl http://showdown-svc
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
  0      0   0      0   0      0      0      0                              0<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>

Q5. Rolling Update & Rollback 

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl set image deployment/showdown-web nginx=nginx:1.26-alpine -n exam-ns
deployment.apps/showdown-web image updated

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl rollout status deployment/showdown-web -n exam-ns
deployment "showdown-web" successfully rolled out

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl rollout undo deployment/showdown-web -n exam-ns
deployment.apps/showdown-web rolled back

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get deployment showdown-web -n exam-ns -o jsonpath='{.spec.template.spec.containers[0].image}'
nginx:1.25-alpine


Q6. Troubleshooting: Break & Fix

a) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl apply -f broken.yaml
pod/broken-pod created
service/broken-svc created

b) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl describe pod broken-pod -n exam-ns

c) PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl set image pod/broken-pod web=nginx:alpine -n exam-ns
pod/broken-pod image updated
PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get pod broken-pod -n exam-ns
NAME         READY   STATUS             RESTARTS   AGE
broken-pod   0/1     ImagePullBackOff   0          21m

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> (Get-Content broken.yaml -Raw).Replace('nginx:does-not-exist','nginx:alpine') | Set-Content broken.yaml
>> 
>> kubectl apply -f broken.yaml
pod/broken-pod configured
service/broken-svc unchanged

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get endpoints broken-svc -n exam-ns
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME         ENDPOINTS   AGE
broken-svc   <none>      22m

PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl edit service broken-svc -n exam-ns
PS C:\Users\shree\Desktop\5MCA-DevOps\git-docker-kubernetes-zero-to-hero\docker-exam> kubectl get endpoints broken-svc -n exam-ns
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME         ENDPOINTS   AGE
broken-svc   <none>      26m

