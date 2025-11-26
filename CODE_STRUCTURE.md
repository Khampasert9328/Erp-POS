# โครงสร้างโค้ด ERP POS

## 📱 ข้อมูลโปรเจกต์
- **ชื่อโปรเจกต์**: erp_pos
- **เวอร์ชัน**: 1.0.0+1
- **Flutter SDK**: >=2.19.0 <3.0.0
- **แพลตฟอร์ม**: Android, iOS, Web, Linux, macOS, Windows

## 📁 โครงสร้างไฟล์หลัก

### 1. **lib/main.dart** - จุดเริ่มต้นของแอป
- กำหนด Provider ทั้งหมด (State Management)
- ตั้งค่า Theme และ Routing
- เริ่มต้นที่ `OnboardingScreen()`

### 2. **lib/constant/** - ค่าคงที่
```
constant/
├── api_path.dart      # API endpoints
├── data.dart          # ข้อมูลคงที่
├── enum.dart          # Enum definitions
├── images.dart        # รูปภาพ
├── routes.dart        # การกำหนด route
└── theme.dart         # Theme และสี
```

### 3. **lib/model/** - Data Models (34 ไฟล์)
```
model/
├── area/              # โมเดลพื้นที่
├── badrequest/        # Validation errors
├── caculate/          # คำนวณเงิน
├── category/          # หมวดหมู่
├── checkexpiredpackage/  # ตรวจสอบแพ็กเกจ
├── connect/           # Authentication & Connection
├── createoffsession/  # สร้าง session
├── createordermodel/  # สร้างออเดอร์
├── createOrderMore/   # สร้างออเดอร์เพิ่มเติม
├── createsessoin/     # สร้าง session
├── deleteorder/       # ลบออเดอร์
├── food_menu_model.dart
├── foodmenu/          # เมนูอาหาร
├── generateqrmmoney/  # สร้าง QR Code (m-money)
├── getaccount/        # ดึงข้อมูลบัญชี
├── getorderbyissuedate/  # ดึงออเดอร์ตามวันที่
├── getorderbylistid/  # ดึงออเดอร์ตาม ID
├── getpackage/        # ดึงแพ็กเกจ
├── getsesion/         # ดึง session
├── gettableall/       # ดึงข้อมูลโต๊ะทั้งหมด
├── order/             # ออเดอร์
├── ordertable/        # ออเดอร์โต๊ะ
├── paymentcash/       # ชำระเงินสด
├── refreshtoken/      # Refresh token
├── table/             # โต๊ะ
├── updateorder/       # อัปเดตออเดอร์
├── updatestatus/      # อัปเดตสถานะ
└── updatetable/       # อัปเดตโต๊ะ
```

### 4. **lib/pages/** - หน้าจอ UI (59 ไฟล์)
```
pages/
├── add_food_menu/           # เพิ่มเมนูอาหาร
├── bill/                    # ใบเสร็จ
│   ├── detail/              # รายละเอียดบิล
│   └── reportbill/         # รายงานบิล
├── Bill/                    # หน้าบิล
├── bluetooth/               # พิมพ์บลูทูธ
├── Dasboard/                # แดชบอร์ด
├── detailordertable/        # รายละเอียดออเดอร์โต๊ะ
├── food_menu/               # เมนูอาหาร
├── food_menu_detail/        # รายละเอียดเมนู
├── homepage/                # หน้าหลัก
├── login/                   # เข้าสู่ระบบ
├── onboardingscreen/        # หน้าต้อนรับ
├── Order/                   # ออเดอร์
├── selected_menu_order/     # เมนูที่เลือก
├── table/                   # โต๊ะ
│   └── components/          # คอมโพเนนต์ย่อย
└── table_detail/            # รายละเอียดโต๊ะ
```

### 5. **lib/provider/** - State Management (23 ไฟล์)
```
provider/
├── areaprovider/            # จัดการพื้นที่
├── category/                # หมวดหมู่
├── checkexpiredpackage/      # ตรวจสอบแพ็กเกจ
├── confirmpaymentbybcel/    # ยืนยันการชำระ BCEL
├── createordertobackhome/   # สร้างออเดอร์กลับบ้าน
├── deleteorder/             # ลบออเดอร์
├── foodmenu/                # เมนูอาหาร
├── generateQR/              # สร้าง QR Code
├── generateqrmmoney/        # สร้าง QR m-money
├── getaccount/              # ดึงบัญชี
├── getorderbyissuedate/     # ดึงออเดอร์ตามวันที่
├── getordertable/           # ดึงออเดอร์โต๊ะ
├── gettableall/             # ดึงโต๊ะทั้งหมด
├── listtable/               # รายการโต๊ะ
├── offsession/              # ปิด session
├── paycash/                 # ชำระเงินสด
├── sessoin/                 # Session
├── switch/                  # สวิตช์
├── tableprovider/           # จัดการโต๊ะ
└── updatetable/             # อัปเดตโต๊ะ
```

### 6. **lib/services/** - API Services (32 ไฟล์)
```
services/
├── checkexpiredpackage/     # ตรวจสอบแพ็กเกจ
├── confirmpaymentbybcelone/  # ยืนยันการชำระ BCEL
├── connect/                 # Authentication
│   ├── connect_authorize.dart
│   ├── connect_token.dart
│   ├── create_tenant.dart
│   └── validate_user.dart
├── createroder/             # สร้างออเดอร์
├── createsessoin/           # สร้าง session
├── deleteorder/             # ลบออเดอร์
├── generateqrBCEL/          # สร้าง QR BCEL
├── gerneratem-money/        # สร้าง QR m-money
├── getaccount/              # ดึงบัญชี
├── getArea/                 # ดึงพื้นที่
├── getcategory/             # ดึงหมวดหมู่
├── getfoodmenu/             # ดึงเมนูอาหาร
├── getorderbyissuedate/     # ดึงออเดอร์ตามวันที่
├── getorderbylistid/        # ดึงออเดอร์ตาม ID
├── getpackage/              # ดึงแพ็กเกจ
├── getsession/              # ดึง session
├── gettable/                # ดึงโต๊ะ
├── insertArea/              # เพิ่มพื้นที่
├── offsession/              # ปิด session
├── ordertable/              # ออเดอร์โต๊ะ
├── paymentcash/             # ชำระเงินสด
├── refreshtoken/            # Refresh token
├── updateorder/             # อัปเดตออเดอร์
├── updatestatus/            # อัปเดตสถานะ
└── updatetable/             # อัปเดตโต๊ะ
```

### 7. **lib/widget/** - Widgets ที่ใช้ซ้ำ (24 ไฟล์)
```
widget/
├── add_amount_detail.dart
├── add_amount.dart
├── add_food_type_dialog.dart
├── add_on_dialog.dart
├── app_button.dart
├── app_textfield.dart
├── bottombar_of_bill.dart
├── calculate_money.dart
├── eat_resturant.dart
├── erp_textfield.dart
├── food_filter_dialog.dart
├── food_menu_card.dart
├── list_account_bcelone.dart
├── list_account_mmoney.dart
├── order_to_take_home.dart
├── paycash_detail.dart
├── paymentbybcel.dart
├── paymentbymoney.dart
├── paymentmethod_body.dart
├── paymentmethod.dart
├── place_to_eat_card.dart
├── selected_menu_card_expand.dart
├── selected_menu_card.dart
└── style.dart
```

### 8. **lib/utils/** - Utilities (10 ไฟล์)
```
utils/
├── check_color.dart
├── check_status_bill.dart
├── check_status.dart
├── formattime.dart
├── loading.dart
├── set_size.dart
├── setdata/
│   └── setdata_provider.dart
├── sharepreference/
│   └── share_pre_count.dart
├── sqlite/
│   └── cartegory_sqlite.dart
└── transaction/
    └── transaction.dart
```

### 9. **lib/bussiness logic/** - Business Logic
```
bussiness logic/
└── authentication.dart      # Logic การยืนยันตัวตน
```

## 🔧 Build Configuration

### Android (`android/app/build.gradle`)
- **compileSdkVersion**: 33
- **minSdkVersion**: 20
- **targetSdkVersion**: 33
- **applicationId**: com.example.erp_pos
- **versionCode**: 1
- **versionName**: 1.0.1
- **Kotlin**: 1.8.10

### Dependencies หลัก (pubspec.yaml)
- **State Management**: `provider: ^6.0.3`, `get: ^4.6.5`
- **HTTP**: `dio: ^5.0.0`
- **UI**: `flutter_screenutil`, `pie_chart`, `google_nav_bar`
- **Storage**: `shared_preferences`, `sqflite`
- **Payment**: `devla_sunmi`, `codecamp_onepay`
- **QR Code**: `qr_flutter`
- **Print**: `devla_sunmi` (Sunmi printer)

## 🏗️ สถาปัตยกรรม

### Pattern ที่ใช้:
1. **Provider Pattern** - สำหรับ State Management
2. **Service Layer** - แยก API calls ออกมา
3. **Model Layer** - แยก Data Models
4. **Widget Reusability** - แยก Widgets ที่ใช้ซ้ำ

### Flow การทำงาน:
```
UI (Pages) 
  ↓
Provider (State Management)
  ↓
Service (API Calls)
  ↓
Model (Data Structure)
```

## 📝 ฟีเจอร์หลัก
1. ✅ การจัดการโต๊ะ (Table Management)
2. ✅ เมนูอาหาร (Food Menu)
3. ✅ สร้างออเดอร์ (Order Creation)
4. ✅ ใบเสร็จ (Bill/Invoice)
5. ✅ การชำระเงิน (Payment)
   - เงินสด (Cash)
   - BCEL One
   - m-money (QR Code)
6. ✅ Session Management
7. ✅ Authentication & Authorization
8. ✅ รายงาน (Reports)
9. ✅ พิมพ์บลูทูธ (Bluetooth Printing)

## 🔐 Security
- JWT Token Authentication
- Refresh Token Support
- SSL Certificate Override (Development)

## 📱 Platform Support
- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Linux
- ✅ macOS
- ✅ Windows
