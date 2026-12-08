# AI-Powered Vehicle Counting System (FluxAI)

> **Note:** Personal fork of [`umutsar/MultiDisciplinaryIntegratedProject`](https://github.com/umutsar/MultiDisciplinaryIntegratedProject), developed as part of the **FE401 – Multidisciplinary Integrated Project** team effort. Maintained here to document the system architecture and my role in API verification, validation, and documentation.

---

## Overview

Real-time vehicle detection and counting system combining edge computer vision, a backend REST API, and a mobile client:

* **Edge & Vision:** Raspberry Pi 4 + Camera Module with **YOLOv3** and **SORT** tracking to detect vehicles and prevent duplicate counts.
* **Backend & Database:** **Node.js (Express.js)** REST API with **SQLite** (`vehicle_counter.db`) for storing count logs.
* **Mobile App:** Displays live and historical vehicle count data.

---

## My Role & Contributions

In this multidisciplinary group project, my focus was **API verification, input validation, error handling, and documentation** rather than core computer vision or backend implementation:

* **Postman API Checks:** Verified core endpoints (`POST /vehicle-count`, `GET /vehicle-count`, `GET /history`, `GET /health`) by checking request/response payloads and HTTP status codes.
* **Validation & Error Cases:** Reviewed and verified handling of missing fields, invalid data types, malformed JSON payloads, and error responses (`400 Bad Request`, `500 Internal Server Error`) to prevent corrupted database entries.
* **Documentation:** Prepared project/test documentation and structured the repository overview.

---

## API Endpoints

| Method | Endpoint | Description | Expected Responses |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Verifies server availability | `200 OK` (`{"status": "ok"}`) |
| `POST` | `/vehicle-count` | Stores a new vehicle count log (`camera_id`, `count`) | `201 Created` / `400 Bad Request` / `500 Server Error` |
| `GET` | `/vehicle-count` | Retrieves the most recent vehicle count record | `200 OK` |
| `GET` | `/history?limit=50` | Retrieves the latest *N* historical count logs | `200 OK` |

---

## Tech Stack

* **Vision & Tracking:** Python, OpenCV, NumPy, YOLOv3, SORT
* **Backend & Storage:** Node.js, Express.js, SQLite
* **API Testing:** Postman
* **Hardware:** Raspberry Pi 4, Camera Module
