# Assignment No. 4 – API Testing

## Intern & Program Details
- **Name:** Amna Mazhar
- **Program:** 10Pearls Shine Internship — SQA (Manual + Automation)
- **Target API:** [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
- **Tools Used:** Postman, Apache JMeter 5.6.3, GitHub

---

## Project Overview
This repository contains the Postman API test collection, environment file, Apache JMeter load test plan, and execution screenshots for **Assignment No. 4 – API Testing**. Functional validation of CRUD operations (`GET`, `POST`, `PUT`, `DELETE`) was performed in Postman using automated JavaScript test scripts, and load testing was performed using Apache JMeter.

---

## Repository Contents
1. `Assignment 4 - JSONPlaceholder API Testing...` (`.postman_collection.json`) — Postman Collection (v2.1.0) with 5 requests and automated test scripts.
2. `JSONPlaceholder Environment.postman_environment.json` — Postman Environment defining the `baseUrl` variable (`https://jsonplaceholder.typicode.com`).
3. `JSONPlaceholder_Load_Test.jmx` — Apache JMeter Test Plan configured for load testing `GET /posts/1`.
4. `postman Screenshot.png` — Screenshot of Postman Collection Runner results (17/17 tests passed).
5. `Loadtest Screenshot1.png` — Screenshot of JMeter **View Results Tree** listener (`200 OK` responses).
6. `Loadtest Screenshot2.png` — Screenshot of JMeter **Summary Report** listener with performance metrics.
7. `README.md` — Instructions on how to run the tests and a summary of results.

---

## How to Run the Postman Tests
1. Open **Postman** and go to your workspace.
2. Click **Import** (top-left) and select both exported JSON files:
   - The **Postman Collection** file (`Assignment 4 - JSONPlaceholder API Testing...`)
   - The **Postman Environment** file (`JSONPlaceholder Environment.postman_environment.json`)
3. In the top-right **Environment** dropdown, select **`JSONPlaceholder Environment`**.
4. To run an individual request, select it inside the collection, click **Send**, and open the **Test Results** tab.
5. To run the entire collection:
   - Click the three dots (`...`) next to the collection name $\rightarrow$ **Run**.
   - Click the orange **Run** button to execute all 5 requests (`GET All Posts`, `GET Single Post`, `POST`, `PUT`, `DELETE`).

### Postman Execution Results Summary
- **Total Assertions:** 17
- **Passed:** 17 | **Failed:** 0 | **Errors:** 0
- **Duration:** 2s 655ms
- **Average Response Time:** 432 ms

---

## How to Run the Apache JMeter Load Test
1. Make sure **Java JDK** is installed (`java -version` in Command Prompt) and **Apache JMeter 5.6.3** is extracted.
2. Open the `bin` folder inside Apache JMeter and launch **`jmeter.bat`**.
3. Go to **File $\rightarrow$ Open** and select **`JSONPlaceholder_Load_Test.jmx`**.
4. Verify the **Thread Group** settings:
   - **Number of Threads (Users):** `10`
   - **Ramp-Up Period:** `5` seconds
   - **Loop Count:** `5` (Total Requests = `50`)
   - **HTTP Request:** `GET https://jsonplaceholder.typicode.com/posts/1`
5. Click the green **Start (Play)** button to run the test.
6. Check the results in **View Results Tree** and **Summary Report**.

### JMeter Performance Test Results Summary
| Metric | Result |
| :--- | :---: |
| **# Samples** | 50 |
| **Average Response Time** | 218 ms |
| **Min / Max Response Time** | 99 ms / 1494 ms |
| **Std. Dev.** | 235.80 |
| **Error %** | 0.00% |
| **Throughput** | 9.2 req/sec |
| **Received / Sent KB/sec** | 11.88 / 1.25 |
| **Avg. Bytes** | 1323.6 |
