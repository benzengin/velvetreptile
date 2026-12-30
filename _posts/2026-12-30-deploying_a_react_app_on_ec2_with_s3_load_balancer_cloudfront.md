---
title: "Hands-On AWS Project: Deploying a React App on EC2 with S3, Load Balancer & CloudFront"
date: 2026-12-30 10:49:00 +0100
categories: [AWS, Cloud Architecture, DevOps]
tags: [aws, react, ec2, nginx, s3, load-balancer, cloudfront, cdn]
toc: true
---
{% raw %}
## Table of Contents

* [Section 1: Compute & Web Server Setup](#section-1-compute--web-server-setup)

  * [1.1 Deploying React on Amazon EC2 with Nginx](#11-deploying-react-on-amazon-ec2-with-nginx)

    * [Example](#example)

  * [1.2 Handling Memory Limits & Port 80 Routing](#12-handling-memory-limits--port-80-routing)

    * [Example](#example-1)

* [Section 2: Decoupled Storage & Media Delivery](#section-2-decoupled-storage--media-delivery)

  * [2.1 Storing & Serving Media from Amazon S3](#21-storing--serving-media-from-amazon-s3)

    * [Example](#example-2)

* [Section 3: High Availability & Global CDN](#section-3-high-availability--global-cdn)

  * [3.1 Traffic Management with an AWS Load Balancer](#31-traffic-management-with-an-aws-load-balancer)

    * [Example](#example-3)

  * [3.2 Low Latency Delivery with Amazon CloudFront](#32-low-latency-delivery-with-amazon-cloudfront)

    * [Example](#example-4)

## Section 1: Compute & Web Server Setup

*Running a production React build reliably on a Linux EC2 instance served through Nginx.*

### 1.1 Deploying React on Amazon EC2 with Nginx

In development, React runs via a local dev server—never use that in production. Instead, compile React into static HTML, CSS, and JavaScript bundles (`build/` or `dist/`) and serve them efficiently with **Nginx** on an Amazon EC2 instance.

* **Production performance:** Nginx serves static assets with minimal CPU and memory overhead.

* **Full OS control:** Teaches practical Linux administration, SSH access, and service management.

* **Clean SPA routing:** Configures fallback rules so client-side React routes do not return `404`.

#### Example

Launch an EC2 instance and serve a compiled React build with Nginx:

1. **Launch EC2:** Provision an Ubuntu `t2.micro` or `t3.micro` instance with Security Group rules allowing SSH (`22`) from your IP and HTTP (`80`).

2. **Install Nginx & Node.js:** SSH into the instance and run `sudo apt update && sudo apt install -y nginx nodejs npm`.

3. **Build React App:** Clone your repository, run `npm install && npm run build`, and copy the output into `/var/www/html/`.

4. **Restart Nginx:** Test config syntax with `sudo nginx -t` and reload via `sudo systemctl restart nginx`.

### 1.2 Handling Memory Limits & Port 80 Routing

Running `npm run build` on small free-tier EC2 instances (1 GB RAM) frequently fails with out-of-memory kills. Adding **swap space** gives the Linux kernel breathing room, while proper Nginx `try_files` rules fix broken SPA page refreshes on Port `80`.

* **Prevents build crashes:** Swap memory absorbs short RAM spikes during `npm` bundling.

* **Fixes deep-link refreshes:** Ensures routes like `/dashboard` or `/profile` resolve back to `index.html`.

* **Reliable uptime:** Keeps Nginx listening cleanly on standard HTTP Port `80`.

#### Example

Stabilize builds and routing on a `t2.micro` Linux host:

1. **Create Swap File:** Run `sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`.

2. **Configure SPA Fallback:** Inside `/etc/nginx/sites-available/default`, update `location /` with `try_files $uri $uri/ /index.html;`.

3. **Verify Firewall & SG:** Confirm `ufw` (if enabled) and the AWS Security Group both permit inbound TCP Port `80`.

4. **Test Refresh:** Open `http://<ec2-public-ip>/some-route` in your browser and refresh to confirm `200 OK`.

## Section 2: Decoupled Storage & Media Delivery

*Separating heavy media assets from your compute instance so EC2 stays lean and fast.*

### 2.1 Storing & Serving Media from Amazon S3

Storing images, videos, and large static files directly on EC2 disks wastes EBS storage, complicates scaling, and ties up web server bandwidth. **Amazon S3** decouples storage from compute so your React app fetches media directly over HTTPS.

* **Independent scaling:** Add terabytes of media without resizing your EC2 instance.

* **Lower EC2 load:** Offloads asset bandwidth away from Nginx.

* **Proper browser rendering:** Setting accurate `Content-Type` headers ensures images and scripts render cleanly instead of downloading as raw files.

#### Example

Upload media assets to S3 and reference them inside React:

1. **Create S3 Bucket:** Provision a uniquely named bucket in your preferred AWS region.

2. **Upload with Content-Type:** Upload images/videos with explicit metadata (e.g., `image/png`, `image/jpeg`, `video/mp4`) and configure read access or CORS as needed.

3. **Update React Code:** Replace local media paths with the S3 object URLs (or store the base URL in a `.env` variable like `VITE_MEDIA_URL`).

4. **Verify Delivery:** Open browser DevTools → **Network** tab and confirm media returns `200 OK` from S3 with the correct `Content-Type`.

## Section 3: High Availability & Global CDN

*Putting a Load Balancer in front of EC2 and accelerating global delivery through CloudFront Edge Locations.*

### 3.1 Traffic Management with an AWS Load Balancer

Pointing users straight at an EC2 public IP creates a single point of failure and exposes your instance directly. An **AWS Application Load Balancer (ALB)** terminates incoming requests cleanly, runs health checks, and distributes traffic across healthy instances.

* **High availability:** Automatically routes traffic away from unhealthy EC2 instances.

* **Stable endpoint:** Gives you a consistent DNS hostname even if the underlying EC2 IP changes.

* **Tighter security:** Allows restricting EC2 Port `80` strictly to the Load Balancer's security group.

#### Example

Place an Application Load Balancer in front of your Nginx EC2 instance:

1. **Create Target Group:** Configure an HTTP Target Group on Port `80` with health check path `/` expecting `200`.

2. **Register EC2:** Add your EC2 instance to the target group and wait until its status reports `healthy`.

3. **Provision ALB:** Create an internet-facing ALB spanning at least two subnets with a listener on Port `80` forwarding to the target group.

4. **Test Endpoint:** Open the ALB DNS name in your browser and confirm your React app loads seamlessly.

### 3.2 Low Latency Delivery with Amazon CloudFront

Even with an ALB, users far from your AWS region experience higher latency on every page load. Connecting your ALB to **Amazon CloudFront** caches content at global **Edge Locations** closest to your users, dramatically reducing response times.

* **Global low latency:** Serves cached HTML, CSS, JS, and assets from nearby Edge Locations.

* **Reduced origin load:** Shields your ALB and EC2 instances from repetitive static traffic.

* **HTTPS ready:** Terminates TLS cleanly at the edge with AWS-managed certificates.

#### Example

Complete the full `EC2 → Load Balancer → CloudFront` delivery pipeline:

1. **Create Distribution:** In Amazon CloudFront, create a new distribution and select your **ALB DNS name** as the origin domain.

2. **Configure Viewer Policy:** Set the viewer protocol policy to **Redirect HTTP to HTTPS** and allow standard `GET, HEAD` methods.

3. **Deploy Distribution:** Wait a few minutes for CloudFront to propagate your distribution across Edge Locations.

4. **Verify Caching:** Open the `https://<id>.cloudfront.net` domain in DevTools and inspect the `x-cache` response header (`Miss from cloudfront` on the first load, `Hit from cloudfront` on subsequent loads).
{% endraw %}
