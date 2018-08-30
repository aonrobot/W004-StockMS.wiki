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
    "tax_type": "without_tax",
    "comment": "",
    "status": "create",             (create, waitTF, complete)
    "date": "2018-08-29"
  },
  "lineitems" : [
   {
      "product_id": 1,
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

## 2. Update
xxx
_____

## 3. Delete
xxx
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
_____