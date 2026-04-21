# 🚀 Backend Deployment on EKS (Ingress Setup)

---

## 📋 **Prerequisites**

* The file `Setting_up_backend_images.yml` should be completed and the backend images should be pushed to ECR repository.
* Ingress controller should be installed in your `eksctl` cluster.

  * You can refer to:

    ```
    https://github.com/RamDhamdar2313/kubernetes/blob/main/ingress-controller/EKS_Ingress_Controller_Setup.md
    ```

---

## 🛠️ **Steps**

---

## 🌐 1. Creating Namespace for CloudBlitz

```bash
kubectl create namespace cloudblitz
```

---

## ⚙️ 2. Updating the `deployment.yaml` Files for Backend

---

### 🔐 Auth Service

* Login to AWS console → ECR → `auth-service` repository
* Copy the image URI for auth-service

```bash
vim cdec/app/backend/auth-service/k8s/deployment.yaml
```

* Change the **image field** in the `deployment.yaml` file to the copied image URI from ECR repository and save the file

```bash
kubectl apply -f ~/cdec/app/backend/auth-service/k8s/
```

---

### 📚 Course Service

* Login to AWS console → ECR → `course-service` repository
* Copy the image URI for course-service

```bash
vim cdec/app/backend/course-service/k8s/deployment.yaml
```

* Change the **image field** in the `deployment.yaml` file to the copied image URI from ECR repository and save the file

```bash
kubectl apply -f ~/cdec/app/backend/course-service/k8s/
```

---

### 📝 Enrollment Service

* Login to AWS console → ECR → `enrollment-service` repository
* Copy the image URI for enrollment-service

```bash
vim cdec/app/backend/enrollment-service/k8s/deployment.yaml
```

* Change the **image field** in the `deployment.yaml` file to the copied image URI from ECR repository and save the file

```bash
kubectl apply -f ~/cdec/app/backend/enrollment-service/k8s/
```

---

## ✅ 3. Verify Services and Deployments

```bash
kubectl get deployments -n cloudblitz
kubectl get services -n cloudblitz
```

* Note the **ClusterIP** of each service

---

## 🧪 4. Test Connectivity Using BusyBox

```bash
kubectl run -it --rm --namespace cloudblitz --image=busybox:latest busybox -- sh
```

Inside the BusyBox container, use `wget` to test connectivity:

---

### 🔐 Auth Service

```bash
wget -qO- http://<auth-service-cluster-ip>:8081/api/auth/health
```

---

### 📚 Course Service

```bash
wget -qO- http://<course-service-cluster-ip>:8082/api/course/health
```

---

### 📝 Enrollment Service

```bash
wget -qO- http://<enrollment-service-cluster-ip>:8083/api/enrollment/health
```

---

## 🌍 5. Apply Ingress Resource

```bash
kubectl apply -f ~/cdec/app/backend/k8s/ingress.yaml
```

---

## 🔍 6. Verify Ingress

```bash
kubectl get ingress -n cloudblitz
```

* Note the **EXTERNAL-IP** of the ingress resource
* It may take a few minutes to be assigned

---

## 🔗 7. Access Backend Services

Once EXTERNAL-IP is available, access:

---

### 🔐 Auth Service

```bash
http://<EXTERNAL-IP>/api/auth/health
```

---

### 📚 Course Service

```bash
http://<EXTERNAL-IP>/api/course/health
```

---

### 📝 Enrollment Service

```bash
http://<EXTERNAL-IP>/api/enrollment/health
```

---

## 🎉 Final Verification

If all health endpoints are accessible successfully:

* ✅ Backend services are deployed
* ✅ Services are reachable
* ✅ Ingress routing is working correctly

---
