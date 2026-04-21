# 🌐 Frontend Deployment on S3 + CloudFront

---

## 📋 **Prerequisites**

* ALL other files are setup and working
* The S3 bucket should be empty
* The CloudFront distribution backend should be deployed and working
* AWS s3 ls command should be working local machine

  * Refer to:

    ```
    ../s3_bucket/Setting_up_s3_bucket.yml
    ```

---

## 🛠️ **Steps**

---

## 🪣 1. Configure S3 Bucket

In the S3 bucket created for your CloudFront distribution:

---

### ⚙️ Enable Static Website Hosting

* Go to **Properties section**
* Enable **Static Website Hosting**
* Set:

```text id="9u2s7a"
index.html
```

---

### 🔓 Set Bucket Policy (Public Read Access)

Use the following policy (replace `<your-s3-bucket-name>`):

```json id="3zj4rm"
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<your-s3-bucket-name>/*"
    }
  ]
}
```

---

### 🚫 Disable Block Public Access

* Go to **Permissions section**
* Turn OFF **Block all public access**

> ⚠️ Required for public file access

---

## 📁 2. Configure Frontend Environment

```bash id="sl3k9p"
cd cdec/app/frontend
```

* Edit  or create `.env` file

---

### 🌍 If Deploying on CloudFront

```env id="c8h1ab"
VITE_AUTH_API=https://<cloudfront-domain>/api/auth
VITE_COURSE_API=https://<cloudfront-domain>/api/course
VITE_ENROLLMENT_API=https://<cloudfront-domain>/api/enrollment
```

---

### 🌐 If Deploying on Your Own Domain

```env id="t2m8qe"
VITE_AUTH_API=https://<your-domain>/api/auth
VITE_COURSE_API=https://<your-domain>/api/course
VITE_ENROLLMENT_API=https://<your-domain>/api/enrollment
```

---

* Save the `.env` file after making the necessary changes

---

## 🐳 3. Build Frontend Using Docker

```bash id="g7w9lp"
docker run -it --rm -v ./:/app node-20-alpine sh
```

---

### Inside the Container

```bash id="m1q7vr"
npm install
npm run build
```

---

* After the build is successful, exit the container

---

## 🔄 4. Sync Build Files to S3

```bash id="d5k2zx"
aws s3 sync cdec/app/frontend/build/ s3://<your-s3-bucket-name> --delete
```

---

## ♻️ 5. Invalidate CloudFront Cache

* Go to:

  * CloudFront → Your distribution → **Invalidations** → Create Invalidation

* Enter:

```text id="f4z8nk"
/*
```

* Click **Invalidate**

---

## 🔗 6. Access Frontend Application

* After invalidation completes:

  * Open your **CloudFront distribution URL**

---

## 🎉 Final Result

* ✅ Frontend is hosted on S3
* ✅ Served via CloudFront
* ✅ Connected to backend services (EKS via ALB)
* ✅ Fully working full-stack deployment

---
