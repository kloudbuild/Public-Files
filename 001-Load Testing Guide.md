# 🚀 KloudBuild – Load Testing Guide

### Tool: **k6** · Stack: **t2.medium + Nginx + Node + MongoDB Atlas**

---

## 📘 Phase 0 – Lab Overview & Prerequisites

**Goal:**
Set up everything needed to test how much load `staging.kloudbuild.com` can handle.

### 🎯 What you will measure

* How many **concurrent users** your t2.medium can handle
* **Response times** (avg / p95)
* **Error rate** (HTTP 4xx/5xx, timeouts)
* When **CPU/RAM** on EC2 saturate

### ✅ Requirements

* Application running at: `https://staging.kloudbuild.com`
* Backend: Node.js on same EC2 (t2.medium, Ubuntu 24.04)
* DB: MongoDB Atlas
* Process manager: PM2, fronted by Nginx
* One **separate machine** (your laptop or another VM) to run k6

---

## 🧠 Phase 1 – Define Test Scenarios & Targets

**Goal:** Decide what “good performance” means for KloudBuild.

### 1.1 Test types

You will run:

1. **Smoke Test** – sanity check (small load)
2. **Load Test** – realistic user traffic
3. **API Test** – focus on backend & Atlas
4. **Stress Test** – find breaking point

### 1.2 Performance targets (starting baseline)

You can adjust later, but start with:

* **Pages:** p95 `< 1.5s`
* **APIs:** p95 `< 1.2s`
* **Error rate:** `< 1–2%`
* **Normal CPU:** `< 75%` on EC2

Write these down somewhere; you’ll compare results to them later.

---

## 🛠 Phase 2 – Set Up Load Generator & Install k6

**Goal:** Install k6 on a machine *other than* your app server.

> You can use your **local laptop** or a **separate small EC2**.

### 2.1 Install k6 (Ubuntu / Debian)

#### Execute this Command For Ubuntu 24.04 LTS
```bash
sudo snap install k6
```

### 2.2 Install k6 (macOS with Homebrew)

```bash
brew install k6
```

### 2.3 Verify

```bash
k6 version
```

If you see a version string → ✅ Phase 2 done.

---

## 📁 Phase 3 – Create Load Test Project Structure

**Goal:** Organize your test scripts clearly.

On the load-generator machine:

```bash
mkdir kloudbuild-loadtests
cd kloudbuild-loadtests
touch 01-smoke-test.js 02-load-test.js 03-api-test.js 04-stress-test.js
```

You’ll edit each file in later phases.

---

## 🧪 Phase 4 – Smoke Test (Basic Health Check)

**Goal:** Confirm `staging.kloudbuild.com` responds correctly under small load.

### 4.1 Create `01-smoke-test.js`

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,              // 10 virtual users
  duration: '1m',       // for 1 minute
};

const BASE_URL = 'https://staging.kloudbuild.com';

export default function () {
  const res = http.get(`${BASE_URL}/`);

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 1s': (r) => r.timings.duration < 1000,
  });

  sleep(1); // user think-time
}
```

### 4.2 Run the smoke test

```bash
cd kloudbuild-loadtests
k6 run 01-smoke-test.js
```

✅ **Pass condition**

* Almost all requests return **200**
* Response time generally < 1s
* No big spikes or errors

If this fails → fix app / Nginx / SSL first.

---

## 📈 Phase 5 – Main Load Test (Realistic Browsing Traffic)

**Goal:** Simulate users navigating main pages (Home, About, Academy, etc.) up to 80 VUs on t2.medium.

### 5.1 Create `02-load-test.js`

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 20 },  // ramp to 20 users
    { duration: '3m', target: 20 },  // hold
    { duration: '3m', target: 40 },  // ramp to 40
    { duration: '3m', target: 60 },  // ramp to 60
    { duration: '3m', target: 80 },  // peak at 80
    { duration: '2m', target: 0 },   // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<1500'], // 95% of requests < 1.5s
    http_req_failed: ['rate<0.02'],    // < 2% failed requests
  },
};

const BASE_URL = 'https://staging.kloudbuild.com';

export default function () {
  const pages = [
    '/',
    '/about',
    '/academy',
    '/consulting',
    '/blogs',
    '/careers',
    '/contact',
  ];

  const page = pages[Math.floor(Math.random() * pages.length)];
  const res = http.get(`${BASE_URL}${page}`);

  check(res, {
    'status is 200': (r) => r.status === 200,
  });

  sleep(1);
}
```

### 5.2 Run the load test

```bash
k6 run 02-load-test.js
```

Keep the final summary output; you’ll analyze it in Phase 9.

---

## ⚙️ Phase 6 – API Load Test (Backend + MongoDB Atlas)

**Goal:** Put load on API endpoints only, to test Node backend and Atlas (independent of frontend rendering).

### 6.1 Decide API base

In your code, use whichever is correct now:

```js
const API = 'https://staging.kloudbuild.com/api';
// const API = 'http://54.147.51.165:5000/api';
```

### 6.2 Create `03-api-test.js`

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

// Choose the correct base:
const API = 'https://staging.kloudbuild.com/api';
// const API = 'http://54.147.51.165:5000/api';

export const options = {
  stages: [
    { duration: '1m', target: 20 },
    { duration: '3m', target: 40 },
    { duration: '3m', target: 60 },
    { duration: '2m', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<1200'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  // Example 1 – GET all courses
  const r1 = http.get(`${API}/courses`);
  check(r1, {
    'courses 200': (r) => r.status === 200,
  });

  // Example 2 – POST contact (dummy payload)
  const payload = JSON.stringify({
    name: 'Load Test User',
    email: 'loadtest@example.com',
    message: 'Hello from k6 load test',
  });

  const params = {
    headers: { 'Content-Type': 'application/json' },
  };

  const r2 = http.post(`${API}/contact`, payload, params);
  check(r2, {
    'contact 2xx/3xx': (r) => r.status >= 200 && r.status < 400,
  });

  sleep(1);
}
```

### 6.3 Run the API test

```bash
k6 run 03-api-test.js
```

This will show how well backend + Atlas handle 20–60 concurrent API users.

---

## 💣 Phase 7 – Stress Test (Find the Breaking Point)

**Goal:** Gradually increase users until the system struggles, to know the **upper limit** of t2.medium.

### 7.1 Create `04-stress-test.js`

```js
import http from 'k6/http';

export const options = {
  stages: [
    { duration: '1m', target: 30 },
    { duration: '1m', target: 60 },
    { duration: '1m', target: 90 },
    { duration: '1m', target: 120 },
    { duration: '1m', target: 150 },
    { duration: '2m', target: 180 },
    { duration: '2m', target: 0 },
  ],
};

const BASE_URL = 'https://staging.kloudbuild.com';

export default function () {
  http.get(BASE_URL);
}
```

### 7.2 Run the stress test

```bash
k6 run 04-stress-test.js
```

Here you *expect*:

* Response time to increase at higher stages
* Errors (5xx) when CPU is saturated

That’s normal – this test is about finding limits.

---

## 📡 Phase 8 – Monitor EC2 During Tests

**Goal:** Correlate k6 results with server behavior.

On your **app EC2 (t2.medium)**, SSH in another terminal while tests run.

### 8.1 CPU & memory

```bash
htop
```

Watch:

* Overall CPU %
* Which process uses most CPU (nginx / node / mongo if local)
* RAM and swap usage

### 8.2 PM2 (Node processes)

```bash
pm2 monit
pm2 logs
```

Look for:

* Crashes or restarts
* Slow-query logs
* Timeouts to MongoDB Atlas

### 8.3 Nginx logs

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

Look for:

* **502 / 504** errors
* Connection timeouts

If CloudWatch is configured, later check **CPUUtilization** and **Network** graphs for these time windows.

---

## 📊 Phase 9 – Analyze Results & Decide Capacity

**Goal:** Turn raw k6 output into a clear capacity statement.

For each test, focus on:

### 9.1 Key k6 metrics

* `http_req_duration` → look at **p(95)** and **p(99)**
* `http_req_failed` → should be `< 0.02` (2%) under normal load
* `http_reqs` / `iterations` → how many total requests
* Stages → which user level caused problems

### 9.2 Find your **safe zone**

From **02-load-test.js** and **03-api-test.js**:

* Check stages at **40 VUs**, **60 VUs**, **80 VUs**
* Look at:

  * p95 times vs your targets
  * failure rate
  * EC2 CPU % at those times

Example interpretation:

* At **60 VUs**:

  * p95 = 900 ms, failures = 0.3%, CPU ≈ 65% → ✅ Safe
* At **80 VUs**:

  * p95 = 1300 ms, failures = 1.5%, CPU ≈ 75% → ✅ Still acceptable
* At **120+ VUs** (from stress test):

  * p95 = 3000 ms, failures = 8%, CPU ≈ 95% → ❌ Overloaded

Then you can state:

> “On t2.medium with MongoDB Atlas, `staging.kloudbuild.com` comfortably supports
> **~70–80 concurrent users** under our current usage pattern.”

### 9.3 Write a short internal report

Use a template like:

> **Environment:** t2.medium (2vCPU, 4GB RAM), Nginx + PM2, MongoDB Atlas, staging.
> **Tests:** Smoke, Load (20→80 VUs), API (20→60 VUs), Stress (30→180 VUs).
>
> * At 60 VUs → p95 = X ms, errors = Y%, CPU = Z%.
> * At 80 VUs → p95 = A ms, errors = B%, CPU = C%.
> * Above 120 VUs → p95 and errors increase sharply.
>
> **Conclusion:** Safe capacity = **N concurrent users**, beyond that we must scale or optimize.

---

## 🚀 Phase 10 – Next Steps (Optional Optimization)

Once you know the current limit, you can plan:

* **Scale up**: t2.medium → t3.medium / t3.large
* **Scale out**: multiple EC2 behind ALB
* **Optimize**:

  * Use **PM2 cluster mode** to use both vCPUs
  * Tune Nginx worker/process settings
  * Add API caching (Redis) for read-heavy endpoints
  * Add proper indexes in MongoDB Atlas

---
