CommentValidation
ทำ Unit Test ในส่วนของ EditText โดยทำการ Validate ข้อความก่อนที่จะเพิ่มลง Firebase

#### Test Case #1
- ชื่อเทสเคส : isEmpty
- คำอธิบาย : เช็คข้อความว่าเป็นค่าว่างหรือไม่ ถ้าเป็นค่าว่างให้ Assert False
- ผลคาดหวัง : assertFalse

#### Test Case #2
- ชื่อเทสเคส : isNull
- คำอธิบาย : เช็คข้อความว่าไม่มีค่าหรือไม่ ถ้าไม่มีค่าให้ Assert False
- ผลคาดหวัง : assertFalse

#### Test Case #3
- ชื่อเทสเคส : lengthNotMoreThanOneChar
- คำอธิบาย : เช็คข้อความว่ามีความยาวน้อยกว่าหรือเท่ากับ 1 ตัวอักษรหรือไม่ ถ้าเป็นจริงให้ Assert False
- Assert : False

#### Test Case #4
- ชื่อเทสเคส : lengthMoreThanOneHundredFourtyChar
- คำอธิบาย : เช็คข้อความว่ามีความยาวมากกว่า 140 ตัวอักษรหรือไม่ ถ้าเป็นจริงให้ Assert False
- Assert : False


***