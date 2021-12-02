## API Mebel Kurnia Dokumentasi

Dokumentasi api lengkap disini

## Auth

Authentication Login and Register

---

### **LOGIN**

**Resource:**

url: ``http://mebel-kurnia.evoindo.xyz/api/v1/auth/login.php``

**METHOD** : POST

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
---

### **REGISTER**

**Resource:**

url: ``http://mebel-kurnia.evoindo.xyz/api/v1/auth/regsiter.php``

**METHOD** : POST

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