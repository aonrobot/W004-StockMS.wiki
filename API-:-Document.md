____

### Document Description
#### Document type
##### 1. transfer       = tf
##### 2. invoice        = inv
##### 3. purchase order = po

____

## 1. Create
ก่อนเริ่มการสร้างระบบจะทำการเช็คก่อนว่า product ทั้งหมดใน lineitems มีของใน inventory ทั้งหมดแล้ว ถ้าไม่จะทำการ return created false
### Description
(method: post) : **/api/document**
(body: application/json)
```json
{
  "detail" : {
    "number": "",
    "customer_id": null,
    "ref_id": null,
    "source_wh_id": 1,
    "target_wh_id": null,
    "type": "inv",                  (tf, inv, po)    
    "tax_type": "withoutTax",
    "comment": "",
    "status": "create",             (create, waitTF, complete, cancel)
    "date": "29/08/2018"
  },
  "lineitems" : [
   {
      "product_code": "P0001",
      "amount": 12,
      "price": 100,
      "discount": 200
    }
  ]
}
```
### Result
#### create true
###### Example
```json
{
    "created": true,
    "document_number": "XXX"
}
```
#### create false
###### Example
```json
{
    "created": false,
    "result": [
        {
            "product": {
                "product_id": 1,
                "category_id": 1,
                "code": "P0001",
                "name": "Product ที่ฉันรักที่สุด",
                "unitName": "ชิ้น",
                "description": "รายละเอียด Product",
                "status": "active",
                "created_at": "2018-08-29 00:43:14",
                "updated_at": "2018-08-29 00:43:14"
            },
            "input": 13,
            "quantity": 12,
            "over": 1
        }
    ]
}
```
_____

## 2. Show

### 2.1) by doc number
### Description
(method: get) : **/api/document/{number}**           // ex. TF201808302129001

(method: get) : **/api/document?number={number}**    // ex. TF201808302129001
### Result
#### found
###### Example
```json
{
    "id": 5,
    "number": "TF201809021329001",
    "customer_id": null,
    "ref_id": null,
    "source_wh_id": null,
    "target_wh_id": 1,
    "type": "tf",
    "tax_type": null,
    "comment": "",
    "status": "complete",
    "date": "2018-09-02",
    "created_at": "2018-09-02 13:29:24",
    "updated_at": "2018-09-02 13:29:24",
    "lineitems": {
        "id": 4,
        "document_id": 5,
        "product_id": 1,
        "amount": 18,
        "price": "100.54",
        "discount": "0.00",
        "total": "1809.72",
        "quantity": 20,
        "created_at": "2018-09-02 13:29:24",
        "updated_at": "2018-09-02 13:29:24",
        "product": {
            "product_id": 1,
            "category_id": 1,
            "code": "P0001",
            "name": "Product ที่ฉันรักที่สุด",
            "unitName": "ชิ้น",
            "description": "รายละเอียด Product",
            "status": "active",
            "created_at": "2018-09-02 13:02:28",
            "updated_at": "2018-09-02 13:29:24"
        }
    }
}
```
#### not found
###### Example
```json
{}
```

### 2.2) by type
### Description
(method: get) : **/api/document?type={type}**    // ex. inv
### Result
#### found
###### Example
```json
[
    {
        "id": 1,
        "number": "1",
        "customer_id": 0,
        "ref_id": 0,
        "source_wh_id": 1,
        "target_wh_id": null,
        "type": "inv",
        "tax_type": "with_no_tax",
        "comment": "no comment",
        "status": "create",
        "date": "2018-08-30",
        "created_at": null,
        "updated_at": null
    },
    {
        "id": 8,
        "number": "INV201808301949001",
        "customer_id": null,
        "ref_id": null,
        "source_wh_id": 1,
        "target_wh_id": null,
        "type": "inv",
        "tax_type": null,
        "comment": null,
        "status": "create",
        "date": "2018-08-29",
        "created_at": "2018-08-30 19:49:43",
        "updated_at": "2018-08-30 19:49:43"
    },
    {
        "id": 9,
        "number": "INV201808302102001",
        "customer_id": null,
        "ref_id": null,
        "source_wh_id": 1,
        "target_wh_id": null,
        "type": "inv",
        "tax_type": null,
        "comment": null,
        "status": "create",
        "date": "2018-08-29",
        "created_at": "2018-08-30 21:02:26",
        "updated_at": "2018-08-30 21:02:26"
    }
]
```
#### not found
###### Example
```json
[]
```

### 2.2) by id
### Description
(method: get) : **/api/document?id={id}**    // ex. 7
### Result
#### found
###### Example
```json
{
    "id": 7,
    "number": "TF201808301942001",
    "customer_id": null,
    "ref_id": null,
    "source_wh_id": null,
    "target_wh_id": 1,
    "type": "tf",
    "tax_type": null,
    "comment": "",
    "status": "complete",
    "date": "2018-08-30",
    "created_at": "2018-08-30 19:42:25",
    "updated_at": "2018-08-30 19:42:25"
}
```
#### not found
###### Example
```json
{}
```

_____

## 3. Update
### Description
(method: put) : **/api/document/{document number}**
(body: application/json)
```json
{
  "detail" : {
     "comment": "eiei",
     "date": "29/08/2018"
  },
  "lineitems" : [
    {
      "id": 9,
      "amount": 10,
      "price": 100,
      "discount": 0
    }
  ]
}
```
_____

## 4. Delete
(method: delete) : **/api/document/{document number}**
_____

## 5. Delete Line Item
(method: delete) : **/api/lineitem/{line item id}**
_____

# Document Utility.
_____

## 1. Auto generate document number
### Description
(method: get) : **/api/document/service/gennumber/{type}**
### Result
#### create true
###### Example
```json
"INV2018082901"
```

## 2. Revenue
### Description
(method: get) : **/api/document/service/revenue/{type}** type (today, thisMonth, thisYear)
### Result
###### Example
```json
"1234"
```
_____