# 🚀 Kunal's Guest Generator API

<p align="center">

<img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python">
<img src="https://img.shields.io/badge/Flask-API-black?style=for-the-badge&logo=flask">
<img src="https://img.shields.io/badge/Version-2.0.0-success?style=for-the-badge">
<img src="https://img.shields.io/badge/Status-Online-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge">

</p>

<p align="center">
A fast Flask-based REST API with multiple utility endpoints and JSON responses.
</p>

---

# ✨ Features

* ⚡ High-speed Flask API
* 🌍 Multi-region support
* 🔐 JSON-based REST endpoints
* 📱 Random Android device emulation
* 🚀 Optimized HTTP Sessions
* 🔄 Automatic retry system
* 📦 Lightweight deployment
* ❤️ Health monitoring endpoint
* 📡 Ping endpoint
* 🛡️ Error handling
* 🧩 WSGI compatible

---

# 📂 Project Structure

```
.
├── app.py
├── requirements.txt
├── README.md
└── Procfile (Optional)
```

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/guest-generator-api.git
```

Go into the directory

```bash
cd guest-generator-api
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the server

```bash
python app.py
```

Server starts on

```
http://127.0.0.1:8080
```

---

# 📚 API Endpoints

## Home

```
GET /
```

Returns API information.

Example Response

```json
{
  "name": "Kunal's Guest Generator API",
  "version": "2.0.0",
  "status": "online"
}
```

---

## Generate

```
GET /gen
```

### Parameters

| Parameter       | Type    | Required | Description        |
| --------------- | ------- | -------- | ------------------ |
| name            | string  | No       | Account nickname   |
| count           | integer | No       | Number of accounts |
| region          | string  | No       | Region Code        |
| password_prefix | string  | No       | Password Prefix    |

### Example

```
GET /gen?name=Kunal&count=5&region=IND&password_prefix=KUNAL
```

### Success Response

```json
{
  "success": true,
  "total_requested": 5,
  "total_created": 5,
  "accounts": [
    {
      "uid": "...",
      "password": "...",
      "name": "...",
      "region": "IND",
      "account_id": "...",
      "jwt_token": "..."
    }
  ]
}
```

---

## Regions

```
GET /regions
```

Returns all supported regions.

Example

```json
{
  "available": [
    "ME",
    "IND",
    "ID",
    "VN",
    "TH",
    "BD",
    "PK",
    "TW",
    "CIS",
    "SAC",
    "BR"
  ]
}
```

---

## Health

```
GET /health
```

Example

```json
{
  "success": true,
  "status": "healthy",
  "version": "2.0.0"
}
```

---

## Ping

```
GET /ping
```

Example

```json
{
  "success": true,
  "message": "Pong!",
  "latency_ms": 0.234
}
```

---

# 🌍 Supported Regions

| Code | Language   |
| ---- | ---------- |
| ME   | Arabic     |
| IND  | Hindi      |
| ID   | Indonesian |
| VN   | Vietnamese |
| TH   | Thai       |
| BD   | Bengali    |
| PK   | Urdu       |
| TW   | Chinese    |
| CIS  | Russian    |
| SAC  | Spanish    |
| BR   | Portuguese |

---

# ⚙️ Configuration

Default server

```python
HOST = "0.0.0.0"
PORT = 8080
DEBUG = False
```

---

# 📥 Requirements

```
Flask
requests
urllib3
pycryptodome
```

Install

```bash
pip install Flask requests urllib3 pycryptodome
```

---

# 🚀 Deploy

Compatible with

* Railway
* Render
* VPS
* Docker
* PythonAnywhere
* Replit

---

# 📊 HTTP Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | Success               |
| 400  | Bad Request           |
| 404  | Endpoint Not Found    |
| 500  | Internal Server Error |

---

# 🛠 Built With

* Python
* Flask
* Requests
* PyCryptodome
* urllib3

---

# 👨‍💻 Developer

**Kunal Dhankhar**

Telegram

```
https://t.me/Kunal_Py
```

---

# ⭐ Example Request

```
GET /gen?name=Kunal&count=10&region=IND&password_prefix=KUNAL
```

---

# ❤️ Support

If you like this project, consider giving it a ⭐ on GitHub.

---

# 📜 License

This project is licensed under the MIT License.

---

<p align="center">
Made with ❤️ by <b>Kunal Dhankhar</b>
</p>
