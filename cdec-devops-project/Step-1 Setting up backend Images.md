# 🚀 Step-1 Setting Up THE Backend Images

---

## 📋 **Prerequisites**

* You have a remote instance with Docker installed and configured.
* You have access to the git repository containing the backend images. <b> for those who don't have domain names and are deploying on cloudfront default domain here is the repo </b>
  ```bash
  git clone https://github.com/RamDhamdar2313/cdec.git -b cdec-devops-project
  ```
* You have AWS CLI installed and configured to access your ECR repository.
* `kubens` and `kubectx` are recommended but not mandatory
* EKS cluster should alredy be up and running , although we dont need the cluster in the first step

---

## 🛠️ **Steps**

### 1. 📦 Clone Repository

* Clone the git repo to your remote instance.
* Login to your remote instance and navigate to the cloned repo.

---

## 🗄️ **2. Attaching MongoDB to Backend Services**

### 🔹 Setup MongoDB Atlas

* Go to MongoDB Atlas and create a new cluster if you haven't already.
* Create a new database and collection for your application.

### 🔹 Get Connection String

* In the cluster dashboard:

  * Click **Connect**
  * Choose **Connect your application**
  * Go to **Drivers → Java Version 5.1 or later**
* Copy the connection string provided
* Replace:

  * Username
  * Password
  * Database name

---

### 👤 Creating Users for Database

* Go to **Database and Network Access** section in MongoDB Atlas dashboard
* Click **Add New Database User**
* Create a user with **read and write access**
* Note down:

  * Username
  * Password

---

### 🌐 IP Access List Modification

* Go to **Database and Network Access** section
* Click **Add IP Address**
* Add:

```
0.0.0.0/0
```

> ⚠️ This allows access from any IP (development use only)

---

## 🔗 3. Update Connection Strings in Services

Replace the connection string in `application.yaml` for each service.

---

### 🔐 Auth Service

```bash
cd cdec/app/backend/auth-service/src/main/resources
```

* Open `application.yaml`
* Replace line no.9:

```yaml
${MONGODB_URI:<<your string here>/cb_auth}
```

---

### 📚 Course Service

```bash
cd cdec/app/backend/course-service/src/main/resources
```

* Open `application.yaml`
* Replace line no.9:

```yaml
${MONGODB_URI:<<your string here>/cb_course}
```

---

### 📝 Enrollment Service

```bash
cd cdec/app/backend/enrollment-service/src/main/resources
```

* Open `application.yaml`
* Replace line no.9:

```yaml
${MONGODB_URI:<<your string here>/cb_enrollment}
```

---

## ☁️ 4. Setup AWS ECR

* Login to ECR in your AWS console
* Create **3 repositories**:

  * `auth-service`
  * `course-service`
  * `enrollment-service`

---

## 🔑 5. Login to ECR

* Use the ECR login command from AWS console
* Run it on your remote instance

---

## 🐳 6. Build Docker Images

### 🔐 Auth Service

```bash
cd cdec/app/backend/auth-service
docker build -t auth-service:latest .
```

---

### 📚 Course Service

```bash
cd cdec/app/backend/course-service
docker build -t course-service:latest .
```

---

### 📝 Enrollment Service

```bash
cd cdec/app/backend/enrollment-service
docker build -t enrollment-service:latest .
```

---

## ✅ 7. Verify Images

```bash
docker images
```

---

## 🧪 8. Test Containers

### 🔐 Auth Service

```bash
docker run -d -p 8081:8081 --name test-auth auth-service:latest && sleep 3 && curl -f http://localhost:8081/api/auth/health && docker rm -f test-auth
```

---

### 📚 Course Service

```bash
docker run -d -p 8082:8082 --name test-course course-service:latest && sleep 3 && curl -f http://localhost:8082/api/course/health && docker rm -f test-course
```

---

### 📝 Enrollment Service

```bash
docker run -d -p 8083:8083 --name test-enrollment enrollment-service:latest && sleep 3 && curl -f http://localhost:8083/api/enrollment/health && docker rm -f test-enrollment
```

---

## 🏷️ 9. Tag Docker Images

* Tag images using the **ECR repository URI**
* Found under **View Push Commands** in AWS console

---

## 📤 10. Push Images to ECR

* Use the provided command from AWS console:

```bash
docker push <your-ecr-repo-uri>
```

---

## 🎉 Done!

Your backend services are now:

* Connected to MongoDB Atlas
* Built as Docker images
* Tested locally
* Pushed to AWS ECR

---
