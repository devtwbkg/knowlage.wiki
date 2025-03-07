# คู่มือ Flutter Widgets ที่ควรรู้

## พื้นฐาน Flutter Widgets
Flutter เป็นเฟรมเวิร์กที่ใช้ widget เป็นหัวใจสำคัญในการสร้าง UI โดย widget คือองค์ประกอบพื้นฐานทุกอย่างที่คุณเห็นในแอปพลิเคชัน

## Widget พื้นฐาน

### 1. Text
Widget สำหรับแสดงข้อความที่มีรูปแบบต่างๆ
```dart
Text(
  'สวัสดี Flutter',
  style: TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
  ),
)
```

### 2. Container
Widget อเนกประสงค์ที่สามารถกำหนดการจัดวาง padding, margin, การตกแต่ง และขนาด
```dart
Container(
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(8),
    boxShadow: [
      BoxShadow(
        color: Colors.black.withOpacity(0.1),
        blurRadius: 4,
      ),
    ],
  ),
  child: Text('Container พร้อมสไตล์'),
)
```

### 3. Row และ Column
Widget สำหรับการจัดเรียงองค์ประกอบในแนวนอน (Row) และแนวตั้ง (Column)
```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text('รายการ 1'),
    Text('รายการ 2'),
    Text('รายการ 3'),
  ],
)
```

### 4. Stack
สำหรับการซ้อนทับ widget บนกัน
```dart
Stack(
  children: [
    Image.network('https://example.com/image.jpg'),
    Positioned(
      bottom: 16,
      left: 16,
      child: Text('ข้อความบนรูปภาพ', style: TextStyle(color: Colors.white)),
    ),
  ],
)
```

## Widget การจัดการเลย์เอาท์

### 1. Scaffold
โครงสร้างพื้นฐานของหน้าจอแอป มี AppBar, Body, BottomNavigationBar และอื่นๆ
```dart
Scaffold(
  appBar: AppBar(title: Text('ชื่อแอป')),
  body: Center(child: Text('เนื้อหาหลัก')),
  floatingActionButton: FloatingActionButton(
    onPressed: () {},
    child: Icon(Icons.add),
  ),
  bottomNavigationBar: BottomNavigationBar(items: [
    BottomNavigationBarItem(icon: Icon(Icons.home), label: 'หน้าหลัก'),
    BottomNavigationBarItem(icon: Icon(Icons.search), label: 'ค้นหา'),
  ]),
)
```

### 2. ListView
สำหรับแสดงรายการข้อมูลที่สามารถเลื่อนดูได้
```dart
ListView.builder(
  itemCount: 20,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text('รายการที่ ${index + 1}'),
      subtitle: Text('รายละเอียดเพิ่มเติม'),
      leading: Icon(Icons.star),
      onTap: () {
        // จัดการการแตะ
      },
    );
  },
)
```

### 3. GridView
แสดงข้อมูลในรูปแบบตาราง
```dart
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    mainAxisSpacing: 8,
    crossAxisSpacing: 8,
  ),
  itemCount: 10,
  itemBuilder: (context, index) {
    return Card(
      child: Center(child: Text('รายการ $index')),
    );
  },
)
```

## Widget ปฏิสัมพันธ์

### 1. Button ประเภทต่างๆ
```dart
// ปุ่มพื้นฐาน
ElevatedButton(
  onPressed: () {},
  child: Text('กดฉัน'),
)

// ปุ่มแบบเรียบ
TextButton(
  onPressed: () {},
  child: Text('ตัวเลือก'),
)

// ปุ่มแบบมีเส้นขอบ
OutlinedButton(
  onPressed: () {},
  child: Text('ส่ง'),
)
```

### 2. GestureDetector
สำหรับจัดการการโต้ตอบกับผู้ใช้เช่น แตะ ลาก
```dart
GestureDetector(
  onTap: () {
    // จัดการการแตะ
  },
  onLongPress: () {
    // จัดการการกดค้าง
  },
  child: Container(
    padding: EdgeInsets.all(12),
    color: Colors.amber,
    child: Text('แตะฉัน'),
  ),
)
```

### 3. TextField
สำหรับรับข้อมูลจากผู้ใช้
```dart
TextField(
  decoration: InputDecoration(
    labelText: 'อีเมล',
    hintText: 'กรอกอีเมลของคุณ',
    border: OutlineInputBorder(),
    prefixIcon: Icon(Icons.email),
  ),
  keyboardType: TextInputType.emailAddress,
  onChanged: (value) {
    // จัดการข้อมูลที่เปลี่ยนแปลง
  },
)
```

## Widget ที่จัดการสถานะ (Stateful)

### 1. StatefulWidget
Widget ที่สามารถเปลี่ยนแปลงสถานะภายใน
```dart
class CounterWidget extends StatefulWidget {
  @override
  _CounterWidgetState createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('จำนวนครั้ง: $_counter'),
        ElevatedButton(
          onPressed: _incrementCounter,
          child: Text('เพิ่ม'),
        ),
      ],
    );
  }
}
```

## Widget ด้านการนำทาง

### 1. Navigator
สำหรับจัดการการนำทางระหว่างหน้าจอ
```dart
// การนำทางไปยังหน้าใหม่
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SecondScreen()),
);

// การกลับหน้าก่อนหน้า
Navigator.pop(context);

// การแทนที่หน้าปัจจุบันด้วยหน้าใหม่
Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (context) => HomeScreen()),
);
```

## Widget พิเศษอื่นๆ

### 1. Dialog
สำหรับแสดงข้อความแจ้งเตือนหรือกล่องโต้ตอบ
```dart
showDialog(
  context: context,
  builder: (context) => AlertDialog(
    title: Text('ยืนยัน'),
    content: Text('คุณต้องการดำเนินการนี้หรือไม่?'),
    actions: [
      TextButton(
        onPressed: () => Navigator.pop(context),
        child: Text('ยกเลิก'),
      ),
      TextButton(
        onPressed: () {
          // ดำเนินการเมื่อยืนยัน
          Navigator.pop(context);
        },
        child: Text('ยืนยัน'),
      ),
    ],
  ),
);
```

### 2. SnackBar
แสดงข้อความแจ้งเตือนชั่วคราวด้านล่างของหน้าจอ
```dart
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(
    content: Text('บันทึกข้อมูลเรียบร้อย'),
    action: SnackBarAction(
      label: 'เลิกทำ',
      onPressed: () {
        // ดำเนินการเมื่อกดเลิกทำ
      },
    ),
    duration: Duration(seconds: 3),
  ),
);
```

## การสร้าง Custom Widget

การสร้าง widget เองเพื่อนำมาใช้ซ้ำเป็นแนวปฏิบัติที่ดีเมื่อแอปมีขนาดใหญ่:

```dart
class CustomCard extends StatelessWidget {
  final String title;
  final String subtitle;
  final VoidCallback onTap;

  const CustomCard({
    Key? key,
    required this.title,
    required this.subtitle,
    required this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 4,
      margin: EdgeInsets.all(8),
      child: InkWell(
        onTap: onTap,
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(
                title,
                style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
              ),
              SizedBox(height: 8),
              Text(subtitle),
            ],
          ),
        ),
      ),
    );
  }
}
```