## API Mebel Kurnia Documentasi

Dokumentasi api lengkap disini

[TOC]

### Auth

Authentication Login and Register

#### Login

---

**Resource:**

``http://localhost:8080/api/v1/auth/login.php``

**Params:**

| KEY      | Description |
| -------- | ----------- |
| username | String      |
| password | String      |

**Body**

```json
{

  "status": 200,

  "msg": "Successfuly login!!",

  "data": "abizal"

}
```

#### Register

---

**Resource:**

``http://localhost:8080/api/v1/auth/regsiter.php``

**Params:**

| KEY        | Description |
| ---------- | ----------- |
| username   | String      |
| password   | String      |
| handphone  | Number      |
| created_at | Timestamp   |

**Body**

```json
{

    "status": 200,
    "msg": "Registered Success"

}
```