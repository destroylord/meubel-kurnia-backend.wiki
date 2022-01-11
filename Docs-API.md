## API Mebel Kurnia Dokumentasi

Dokumentasi api lengkap disini

## Auth

Authentication Login and Register

---

### **LOGIN**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/auth/login.php``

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

 "data": {
        "id": "5",
        "username": "abizal"
    }

}
```
---

### **REGISTER**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/auth/regsiter.php``

**METHOD** : POST

**Params:**

| KEY        | Description |
| ---------- | ----------- |
| username   | String      |
| password   | String      |
| handphone  | Number      |

**Body**

```json
{

    "status": 200,
    "msg": "Registered Success"

}
```

## Furniture

### **All Show**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/furniture/show.php``

**METHOD** : GET

**Body**

```json
{
"status": 200,
"msg": "Success",
"data": [
            {
            "id": "2",
            "name": "tapaieehe",
            "images": "hello_world.PNG",
            "price": "60.000",
            "descriptions": "asik",
            "id_category_furniture": "114",
            "created_at": "2021-11-24 04:04:20",
            "updated_at": "2021-11-24 04:07:13"
            }
        ]
}
```

### **Get By Id**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/furniture/showById.php?id={id}``

**METHOD** : GET

**Body**

```json
{
"status": 200,
"msg": "Success",
"data": [
            {
            "id": "2",
            "name": "tapaieehe",
            "images": "hello_world.PNG",
            "price": "60.000",
            "descriptions": "asik",
            "id_category_furniture": "114",
            "created_at": "2021-11-24 04:04:20",
            "updated_at": "2021-11-24 04:07:13"
            }
        ]
}
```

## Checkout

### **Get By Id**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/checkout/store.php``

**METHOD** : POST

**Body**

```json
{
    "status": 200,
    "msg": "Successfuly checkout"
}
```
### **Delete**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/checkout/delete.php?id_checkout={id}``

**METHOD** : POST

**Body**

```json
{
    "status": 200,
    "msg": "Successfuly Deleted"
}
```

## Orders

### **Add Order**

**Resource:**

url: ``http://kurnia-mebel.pancakara.com/api/v1/order/store.php``

**METHOD** : POST

**Params:**

| Key          | Description |
| ------------ | ----------- |
| kode         | string      |
| id_user      | int         |
| id_furniture | int         |
| quantity     | int         |
| price        | string      |
| location     | string      |


**Body**

```json
{
    "status": 200,
    "msg": "Successfuly orders"
}
```
***
