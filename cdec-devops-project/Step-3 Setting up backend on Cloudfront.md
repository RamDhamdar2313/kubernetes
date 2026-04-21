# 🌍 CloudFront Setup (Frontend + Backend Integration)

---

## 📋 **Prerequisites**

* The ALB load balancer should be working fine and displaying health status of the backend services.

---

## 🛠️ **Steps**

---

## ☁️ 1. Create CloudFront Distribution

* Create a new CloudFront distribution in your AWS console.

---

## 🪣 2. Create S3 Bucket (Frontend Origin)

* In S3, create a new bucket
* This bucket will be used as the **origin for CloudFront**
* It will serve **static files of your frontend application**

---

## 🔗 3. Configure Origins

### 📦 Frontend Origin (S3)

* In CloudFront distribution settings:

  * Select the **S3 bucket** created earlier as an origin
  
![](images/image2026-04-21-20-51-12.png)
---

### ⚙️ Backend Origin (ALB)

* In CloudFront distribution settings:

  * Select the **ALB load balancer origin** created earlier
  * This will handle backend service routing

![](images/image2026-04-21-20-49-50.png)
---
![](images/image2026-04-21-20-48-12.png)
---

## ⚙️ 4. Configure Behavior

* Go to the **Behavior tab**
* Add a new behavior:

```text id="6rk6sl"
/api/*
```
* Forward this behavior to the **ALB load balancer origin**

> ✅ Ensures `/api/*` requests go to backend via ALB
> ✅ All other requests go to S3 (frontend)

![](images/image2026-04-21-20-53-41.png)
---
![](images/image2026-04-21-20-52-23.png)
---

## ⏳ 5. Wait for Deployment

* After creating the distribution:

  * Wait for deployment
  * Status should become:

```text id="y3g7qv"
Deployed
```

* Check status in **CloudFront console**

---

## 🔗 6. Access Backend Services

Once deployed, use:

---

### 🔐 Auth Service

```text id="6gm8pq"
http://<cloudfront-domain>/api/auth/health
```

---

### 📚 Course Service

```text id="u6d9ls"
http://<cloudfront-domain>/api/course/health
```

---

### 📝 Enrollment Service

```text id="tw9fka"
http://<cloudfront-domain>/api/enrollment/health
```

---

## 🎉 Final Verification

If all endpoints are accessible:

* ✅ Backend services are deployed
* ✅ CloudFront routing is working
* ✅ ALB + S3 integration is successful
* ✅ Frontend + Backend served via single distribution

---

## 🚀 Next Step

* Deploy your **frontend files to the S3 bucket**
* CloudFront will:

  * Serve frontend from S3
  * Route `/api/*` to backend via ALB

---
