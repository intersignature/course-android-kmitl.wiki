# การเชื่อมต่อ API

## กรแลกเปลี่ยนข้อมูล

เวลารับส่งข้ออมูลถ้าเป็น Web app จะได้เป็น html แต่ถ้าเป็น Android จะได้เป็น Json ไม่ก็ Xml

Ex. ของ Json
```
{
 "name": "John",
 "age": 30
 "cars": [{"model": "Ford"}, {"model": "BMW"}, {“model": "Toyota"}] 
}
```

Ex. ของ Xml
```
<person>
<name>John</name>
<age>30</age>
<person>
```
### การบ้าน

โหลดรูปจากjsonเลย 
มีปุ่มเปลี่ยน grid view & list view
list view แสดงจำนวนlike comment บนรูป
grid view แสดงบนรูปโดยใช้ไอคอน

## เพิ่มเติม
เปลี่ยนuserได้