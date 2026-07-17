<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>แบบฟอร์มเก็บข้อมูลนักเรียน</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;600&display=swap');

        * {
            box-sizing: border-box;
            font-family: 'Sarabun', sans-serif;
        }

        body {
            background-color: #f3e8ff; /* ม่วงอ่อนสบายตา */
            color: #333;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .form-container {
            background-color: #ffffff;
            width: 100%;
            max-width: 800px;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(107, 33, 168, 0.15);
        }

        h2 {
            text-align: center;
            color: #6b21a8; /* ม่วงเข้ม */
            margin-bottom: 30px;
            font-size: 28px;
        }

        fieldset {
            border: 2px solid #e9d5ff;
            border-radius: 8px;
            padding: 20px 25px;
            margin-bottom: 25px;
            background-color: #faf5ff;
        }

        legend {
            background-color: #8b5cf6;
            color: white;
            padding: 6px 20px;
            border-radius: 20px;
            font-weight: 500;
            font-size: 16px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .grid-2-col {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px 25px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            margin-bottom: 10px;
        }

        .full-width {
            grid-column: 1 / -1;
        }

        label {
            font-weight: 500;
            color: #4c1d95;
            margin-bottom: 6px;
        }

        input[type="text"],
        input[type="number"],
        input[type="email"],
        input[type="tel"],
        input[type="date"],
        input[type="url"],
        select,
        textarea {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #c4b5fd;
            border-radius: 6px;
            font-size: 15px;
            outline: none;
            transition: all 0.3s;
        }

        input:focus, select:focus, textarea:focus {
            border-color: #8b5cf6;
            box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.2);
        }

        textarea {
            resize: vertical;
            min-height: 80px;
        }

        .radio-group, .checkbox-group {
            display: flex;
            gap: 15px;
            align-items: center;
            flex-wrap: wrap;
            padding: 8px 0;
        }

        .radio-group label, .checkbox-group label {
            font-weight: normal;
            color: #333;
            margin-bottom: 0;
            display: flex;
            align-items: center;
            gap: 5px;
            cursor: pointer;
        }

        input[type="color"] {
            padding: 0;
            border: none;
            width: 50px;
            height: 40px;
            border-radius: 6px;
            cursor: pointer;
        }

        input[type="file"] {
            padding: 8px;
            background: #fff;
            border: 1px dashed #8b5cf6;
        }

        .terms {
            text-align: center;
            margin: 30px 0 20px;
            color: #4c1d95;
        }

        .button-group {
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        button {
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s, transform 0.1s;
        }

        button:active {
            transform: scale(0.98);
        }

        button[type="submit"] {
            background-color: #7c3aed;
            color: white;
            box-shadow: 0 4px 10px rgba(124, 58, 237, 0.3);
        }

        button[type="submit"]:hover {
            background-color: #6d28d9;
        }

        button[type="reset"] {
            background-color: #e5e7eb;
            color: #4b5563;
        }

        button[type="reset"]:hover {
            background-color: #d1d5db;
        }

        /* Responsive Design สำหรับมือถือ */
        @media (max-width: 600px) {
            .grid-2-col {
                grid-template-columns: 1fr;
            }
            .form-container {
                padding: 20px;
            }
        }
    </style>
</head>
<body>

<div class="form-container">
    <h2>ฟอร์มเก็บข้อมูลประวัตินักเรียน</h2>
    
    <form action="#" method="POST" enctype="multipart/form-data">
        
        <!-- 1. ข้อมูลส่วนตัว -->
        <fieldset>
            <legend>1. ข้อมูลส่วนตัว</legend>
            <div class="grid-2-col">
                <div class="form-group">
                    <label for="title">คำนำหน้า</label>
                    <select id="title" name="title" required>
                        <option value="">-- เลือกคำนำหน้า --</option>
                        <option value="ด.ช.">เด็กชาย</option>
                        <option value="ด.ญ.">เด็กหญิง</option>
                        <option value="นาย">นาย</option>
                        <option value="นางสาว">นางสาว</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="fullname">ชื่อ-นามสกุล</label>
                    <input type="text" id="fullname" name="fullname" placeholder="ตัวอย่าง: สมชาย ใจดี" required>
                </div>
                <div class="form-group">
                    <label for="nickname">ชื่อเล่น</label>
                    <input type="text" id="nickname" name="nickname">
                </div>
                <div class="form-group">
                    <label for="student_id">เลขประจำตัวนักเรียน</label>
                    <input type="number" id="student_id" name="student_id" placeholder="รหัส 5 หลัก" required>
                </div>
                <div class="form-group">
                    <label for="dob">วันเดือนปีเกิด</label>
                    <input type="date" id="dob" name="dob" required>
                </div>
                <div class="form-group">
                    <label for="age">อายุ (ปี)</label>
                    <input type="number" id="age" name="age" min="1" max="100">
                </div>
            </div>
        </fieldset>

        <!-- 2. ข้อมูลการติดต่อ -->
        <fieldset>
            <legend>2. ข้อมูลการติดต่อ</legend>
            <div class="grid-2-col">
                <div class="form-group">
                    <label for="email">อีเมล</label>
                    <input type="email" id="email" name="email" placeholder="example@email.com">
                </div>
                <div class="form-group">
                    <label for="phone">เบอร์โทรศัพท์</label>
                    <input type="tel" id="phone" name="phone" placeholder="08xxxxxxxx" pattern="[0-9]{10}">
                </div>
                <div class="form-group full-width">
                    <label for="address">ที่อยู่ปัจจุบัน</label>
                    <textarea id="address" name="address" placeholder="บ้านเลขที่ หมู่บ้าน ถนน ตำบล อำเภอ..."></textarea>
                </div>
            </div>
        </fieldset>

        <!-- 3. ข้อมูลส่วนบุคคล -->
        <fieldset>
            <legend>3. ข้อมูลส่วนบุคคล</legend>
            <div class="grid-2-col">
                <div class="form-group full-width">
                    <label>เพศ</label>
                    <div class="radio-group">
                        <label><input type="radio" name="gender" value="ชาย" required> ชาย</label>
                        <label><input type="radio" name="gender" value="หญิง"> หญิง</label>
                        <label><input type="radio" name="gender" value="อื่นๆ"> อื่นๆ</label>
                    </div>
                </div>
                <div class="form-group">
                    <label for="religion">ศาสนา</label>
                    <select id="religion" name="religion">
                        <option value="พุทธ">พุทธ</option>
                        <option value="คริสต์">คริสต์</option>
                        <option value="อิสลาม">อิสลาม</option>
                        <option value="อื่นๆ">อื่นๆ</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="blood_group">กรุ๊ปเลือด</label>
                    <select id="blood_group" name="blood_group">
                        <option value="">-- เลือกรุ๊ปเลือด --</option>
                        <option value="A">A</option>
                        <option value="B">B</option>
                        <option value="AB">AB</option>
                        <option value="O">O</option>
                    </select>
                </div>
                <div class="form-group full-width">
                    <label for="province">จังหวัดภูมิลำเนา</label>
                    <input type="text" id="province" name="province" placeholder="เช่น กรุงเทพมหานคร, เชียงใหม่">
                </div>
            </div>
        </fieldset>

        <!-- 4. ความสนใจ -->
        <fieldset>
            <legend>4. ความสนใจ</legend>
            <div class="grid-2-col">
                <div class="form-group full-width">
                    <label>งานอดิเรก (เลือกได้มากกว่า 1 ข้อ)</label>
                    <div class="checkbox-group">
                        <label><input type="checkbox" name="hobby" value="อ่านหนังสือ"> อ่านหนังสือ</label>
                        <label><input type="checkbox" name="hobby" value="เล่นกีฬา"> เล่นกีฬา</label>
                        <label><input type="checkbox" name="hobby" value="ฟังเพลง"> ฟังเพลง</label>
                        <label><input type="checkbox" name="hobby" value="เล่นเกม"> เล่นเกม</label>
                        <label><input type="checkbox" name="hobby" value="วาดรูป"> วาดรูป</label>
                    </div>
                </div>
                <div class="form-group">
                    <label for="fav_color">สีที่ชอบ</label>
                    <input type="color" id="fav_color" name="fav_color" value="#8b5cf6">
                </div>
                <div class="form-group">
                    <label for="fav_website">เว็บไซต์ที่ชอบ (URL)</label>
                    <input type="url" id="fav_website" name="fav_website" placeholder="https://www.example.com">
                </div>
            </div>
        </fieldset>

        <!-- 5. ข้อมูลการศึกษา -->
        <fieldset>
            <legend>5. ข้อมูลการศึกษา</legend>
            <div class="grid-2-col">
                <div class="form-group">
                    <label for="grade">ระดับชั้น</label>
                    <select id="grade" name="grade" required>
                        <option value="">-- เลือกระดับชั้น --</option>
                        <option value="ม.1">มัธยมศึกษาปีที่ 1</option>
                        <option value="ม.2">มัธยมศึกษาปีที่ 2</option>
                        <option value="ม.3">มัธยมศึกษาปีที่ 3</option>
                        <option value="ม.4">มัธยมศึกษาปีที่ 4</option>
                        <option value="ม.5">มัธยมศึกษาปีที่ 5</option>
                        <option value="ม.6">มัธยมศึกษาปีที่ 6</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="room">ห้องเรียน</label>
                    <input type="number" id="room" name="room" min="1" max="20" placeholder="เช่น 1, 2, 3">
                </div>
                <div class="form-group">
                    <label for="plan">แผนการเรียน</label>
                    <select id="plan" name="plan">
                        <option value="วิทย์-คณิต">วิทย์-คณิต</option>
                        <option value="ศิลป์-คำนวณ">ศิลป์-คำนวณ</option>
                        <option value="ศิลป์-ภาษา">ศิลป์-ภาษา</option>
                        <option value="ทั่วไป">ทั่วไป</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="gpa">เกรดเฉลี่ยสะสม (GPA)</label>
                    <input type="number" id="gpa" name="gpa" step="0.01" min="0" max="4.00" placeholder="เช่น 3.50">
                </div>
            </div>
        </fieldset>

        <!-- 6. การอัปโหลดไฟล์ -->
        <fieldset>
            <legend>6. การอัปโหลดไฟล์</legend>
            <div class="grid-2-col">
                <div class="form-group">
                    <label for="profile_pic">รูปภาพประจำตัว</label>
                    <input type="file" id="profile_pic" name="profile_pic" accept="image/*">
                </div>
                <div class="form-group">
                    <label for="document">เอกสารเพิ่มเติม (PDF, DOC)</label>
                    <input type="file" id="document" name="document" accept=".pdf,.doc,.docx">
                </div>
            </div>
        </fieldset>

        <!-- 7. ความคิดเห็นเพิ่มเติม -->
        <fieldset>
            <legend>7. ความคิดเห็นเพิ่มเติม</legend>
            <div class="form-group">
                <label for="comments">แสดงความคิดเห็นหรือข้อเสนอแนะ</label>
                <textarea id="comments" name="comments" placeholder="พิมพ์ความคิดเห็นของคุณที่นี่..."></textarea>
            </div>
        </fieldset>

        <!-- 8. ยืนยันข้อมูล -->
        <div class="terms">
            <label style="cursor: pointer;">
                <input type="checkbox" name="accept_terms" required> 
                ข้าพเจ้าขอยืนยันว่าข้อมูลทั้งหมดเป็นความจริง และยอมรับเงื่อนไขการใช้งาน
            </label>
        </div>

        <div class="button-group">
            <button type="submit">ส่งข้อมูล</button>
            <button type="reset">ล้างข้อมูล</button>
        </div>

    </form>
</div>

</body>
</html>
