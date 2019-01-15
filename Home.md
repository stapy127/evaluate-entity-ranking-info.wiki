# Entity Ranking Evaluation

ขอความร่วมมือเพื่อน ๆ และน้อง ๆ ในการประเมินผลการทำงานของระบบจัดอันดับเอนติตีที่เว็บไซต์ [Evaluation OAGER](http://orion.mikelab.net:22222)

ระบบจัดอันดับเอนติตีจะทำให้คะแนนกับคุณลักษณะ (aspect) ต่าง ๆ ของสินค้าจากรีวิวบนเว็บไซต์ Amazon.com เพื่อทำการจัดอันดับ งานของทุก ๆ คนคือทำการให้คะแนนกับคำนามที่น่าจะเป็นคุณลักษณะของสินค้าประเภทโทรทัศน์ในรีวิวว่าถูกพูดถึงในแง่ใดเพื่อนำมาเปรียบเทียบกับระบบ

## คุณลักษณะ (aspect)

คุณลักษณะในที่นี้คือ feature ต่าง ๆ ของสินค้า ซึ่งก็คือสิ่งที่สินค้าชิ้นนั้นมีหรือเป็น เช่น โทรทัศน์มี feature เป็นความละเอียดของภาพ ขนาด ราคา เป็นต้น สามารถอ่านเพิ่มเติมได้[ที่นี่](https://www.wordstream.com/blog/ws/2017/02/21/features-vs-benefits)

ในกรณีที่รีวิวไม่ได้แสดงความรู้สึกกับคำนามนั้นโดยตรง เช่น "This TV has a good picture quality." คำว่า TV ไม่ได้ถูกแสดงความรู้สึก ดังนั้นจะไม่ถือว่า TV ในประโยคนี้เป็นคุณลักษณะของสินค้า

## การใช้งานเว็บไซต์ประเมินผล

หน้าแรกให้ใส่ชื่อเล่นของตัวเองเป็นภาษาอังกฤษตัวพิมพ์เล็กเพื่อทำการล็อกอิน

[[https://github.com/SuttipatNew/evaluate-entity-ranking-info/blob/master/images/login.PNG|alt=login]]

ในหน้าถัดมาจะพบกับรายการ ID ของสินค้า คลิกเลือกรายการเพื่อแสดงรายการ ID ของผู้รีวิว

[[https://github.com/SuttipatNew/evaluate-entity-ranking-info/blob/master/images/products.PNG|alt=products]]

รายการ ID ของผู้รีวิวที่ทำการรีวิวสินค้าชิ้นนี้ คลิกเลือกรายการเพื่อแสดงรายการประโยคในรีวิว

[[https://github.com/SuttipatNew/evaluate-entity-ranking-info/blob/master/images/reviews.PNG|alt=reviews]]

รายการประโยคในรีวิว คลิกเลือกรายการเพื่อแสดงรายการคำนามที่น่าจะเป็นคุณลักษณะของสินค้า

[[https://github.com/SuttipatNew/evaluate-entity-ranking-info/blob/master/images/sentences.PNG|alt=sentences]]

หน้าการประเมินคำนามที่น่าจะเป็นคุณลักษณะของสินค้า สามารถให้คะแนนได้ 6 ระดับได้แก่ -2 (แง่ลบมากที่สุด), -1, 0 (ไม่เป็นทั้งแง่บวกและแง่ลบ), 1, 2 (แง่บวกมากที่สุด) หรือ Not an aspect (คำนามคำนี้ไม่ใช่คุณลักษณะของสินค้า)

[[https://github.com/SuttipatNew/evaluate-entity-ranking-info/blob/master/images/aspects.PNG|alt=aspects]]

## ตัวอย่างการประเมิน

[[https://github.com/SuttipatNew/evaluate-entity-ranking-info/blob/master/images/example_2.PNG|alt=example]]

คำว่า picture quality ถูกขยายด้วยคำคุณศัพท์ good ซึ่งมีความหมายในแง่บวก แต่ไม่ได้ดีมาก ๆ จึงให้คะแนนคำนี้เป็น 1 จากกนั้นกดปุ่ม Submit เพื่อบันทึกข้อมูล

[ตัวอย่างเพิ่มเติม](https://github.com/SuttipatNew/evaluate-entity-ranking-info/wiki/Examples)

## ตัวอย่างคำนามที่เป็นคุณลักษณะของสินค้าประเภทโทรทัศน์

- TV
- HDMI port
- picture quality
- sound quality
- resolution
- remote
- body