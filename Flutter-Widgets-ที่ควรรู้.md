# คู่มือ Flutter Widgets ที่ควรรู้

## พื้นฐาน Flutter Widgets
Flutter เป็นเฟรมเวิร์กที่ใช้ widget เป็นหัวใจสำคัญในการสร้าง UI โดย widget คือองค์ประกอบพื้นฐานทุกอย่างที่คุณเห็นในแอปพลิเคชัน

## Widget Composition
Widget Composition คือแนวคิดสำคัญใน Flutter ที่เกี่ยวกับการรวม widget หลายๆ ตัวเข้าด้วยกันเพื่อสร้าง UI ที่ซับซ้อน โดยมีหลักการสำคัญดังนี้:

### หลักการพื้นฐานของ Widget Composition

1. **การซ้อนกันเป็นชั้น (Nesting)**: Widget ใน Flutter สามารถซ้อนกันได้หลายชั้น โดย widget แม่ (parent) จะประกอบด้วย widget ลูก (children) หนึ่งตัวหรือมากกว่า

```dart
Container(
  // Parent widget
  child: Column(
    // Child widget ที่เป็น parent ของ widget อื่นๆ อีกที
    children: [
      Text('ข้อความที่ 1'),  // Child widget
      Text('ข้อความที่ 2'),  // Child widget
      Row(
        // Child widget ที่เป็น parent อีกตัว
        children: [
          Icon(Icons.star),  // Child widget
          Text('5.0'),       // Child widget
        ],
      ),
    ],
  ),
)
```

2. **การห่อหุ้ม (Wrapping)**: การห่อหุ้ม widget ด้วย widget อื่นเพื่อเพิ่มความสามารถหรือปรับแต่ง UI

```dart
// การห่อหุ้ม Text ด้วย widget หลายชั้นเพื่อเพิ่มคุณสมบัติ
Padding(
  padding: EdgeInsets.all(8.0),
  child: Container(
    decoration: BoxDecoration(
      color: Colors.blue.withOpacity(0.1),
      borderRadius: BorderRadius.circular(8),
    ),
    padding: EdgeInsets.all(16.0),
    child: Text(
      'ข้อความที่มีการตกแต่ง',
      style: TextStyle(fontSize: 18),
    ),
  ),
)
```

3. **การสร้าง Custom Widget**: การรวม widget ที่ใช้บ่อยเป็น widget ใหม่เพื่อนำกลับมาใช้ซ้ำได้

```dart
// สร้าง Custom Widget จากการรวม widget พื้นฐาน
class ProfileCard extends StatelessWidget {
  final String name;
  final String role;
  final String imageUrl;

  const ProfileCard({
    Key? key,
    required this.name,
    required this.role,
    required this.imageUrl,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // ประกอบ widget หลายตัวเข้าด้วยกัน
    return Card(
      elevation: 4,
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Row(
          children: [
            CircleAvatar(
              radius: 30,
              backgroundImage: NetworkImage(imageUrl),
            ),
            SizedBox(width: 16),
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  name,
                  style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                ),
                Text(
                  role,
                  style: TextStyle(fontSize: 14, color: Colors.grey),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

### ประโยชน์ของ Widget Composition

1. **ความโปร่งใส (Transparency)**: แต่ละ widget ทำหน้าที่เฉพาะตัว ทำให้เข้าใจง่ายว่า widget แต่ละตัวมีหน้าที่อะไร
2. **การนำกลับมาใช้ใหม่ (Reusability)**: สามารถนำ widget ไปใช้ซ้ำในหลายๆ ส่วนของแอปพลิเคชัน
3. **การบำรุงรักษา (Maintainability)**: แก้ไขหรือปรับปรุง widget แต่ละตัวได้ง่ายโดยไม่กระทบส่วนอื่น
4. **การทดสอบ (Testability)**: สามารถทดสอบ widget แต่ละตัวแยกจากกันได้

### แนวทางปฏิบัติที่ดีสำหรับ Widget Composition

1. **แยก widget ให้มีขนาดเล็ก**: แต่ละ widget ควรทำหน้าที่เฉพาะอย่าง ไม่ควรทำงานหลายอย่างในแต่ละ widget เดียว
2. **สร้าง widget ใหม่เมื่อมีการใช้ซ้ำ**: หากมีโค้ดที่ใช้ซ้ำหลายที่ ควรแยกเป็น widget ใหม่
3. **ใช้ const constructor**: เพื่อเพิ่มประสิทธิภาพในการสร้าง widget ที่ไม่มีการเปลี่ยนแปลง
4. **แยก UI และตรรกะ**: widget ที่เกี่ยวกับ UI ควรแยกจาก widget ที่จัดการกับตรรกะหรือสถานะ

### ตัวอย่างการใช้ Widget Composition ในการสร้าง UI ที่ซับซ้อน

```dart
class ProductListItem extends StatelessWidget {
  final String title;
  final String description;
  final double price;
  final String imageUrl;
  final VoidCallback onAddToCart;

  const ProductListItem({
    Key? key,
    required this.title,
    required this.description,
    required this.price,
    required this.imageUrl,
    required this.onAddToCart,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: EdgeInsets.symmetric(vertical: 8, horizontal: 16),
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // ส่วนรูปภาพสินค้า
            ClipRRect(
              borderRadius: BorderRadius.circular(8),
              child: Image.network(
                imageUrl,
                width: 100,
                height: 100,
                fit: BoxFit.cover,
              ),
            ),
            SizedBox(width: 16),
            // ส่วนรายละเอียดสินค้า
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    title,
                    style: TextStyle(
                      fontSize: 18,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  SizedBox(height: 4),
                  Text(
                    description,
                    maxLines: 2,
                    overflow: TextOverflow.ellipsis,
                    style: TextStyle(fontSize: 14),
                  ),
                  SizedBox(height: 8),
                  // ส่วนราคาและปุ่มเพิ่มสินค้า
                  Row(
                    mainAxisAlignment: MainAxisAlignment.spaceBetween,
                    children: [
                      Text(
                        '฿${price.toStringAsFixed(2)}',
                        style: TextStyle(
                          fontSize: 16,
                          fontWeight: FontWeight.bold,
                          color: Colors.green,
                        ),
                      ),
                      ElevatedButton.icon(
                        onPressed: onAddToCart,
                        icon: Icon(Icons.add_shopping_cart, size: 18),
                        label: Text('เพิ่มลงตะกร้า'),
                        style: ElevatedButton.styleFrom(
                          padding: EdgeInsets.symmetric(
                            horizontal: 12,
                            vertical: 8,
                          ),
                        ),
                      ),
                    ],
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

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

## สรุป
การเข้าใจและใช้ widget เหล่านี้อย่างเหมาะสมจะช่วยให้คุณสามารถสร้าง UI ที่ซับซ้อนและมีประสิทธิภาพใน Flutter ได้ แนะนำให้ศึกษาเพิ่มเติมจากเอกสารอ้างอิงของ Flutter เพื่อรายละเอียดเพิ่มเติมของแต่ละ widget และวิธีการใช้งานที่เหมาะสม

Widget Composition เป็นแนวคิดสำคัญที่ช่วยให้คุณสามารถออกแบบและสร้าง UI ที่ซับซ้อนได้อย่างเป็นระเบียบและมีประสิทธิภาพ การแบ่ง UI ออกเป็นส่วนย่อยๆ และนำกลับมาประกอบกันใหม่เป็นวิธีที่ Flutter ใช้ในการสร้าง UI ที่มีความยืดหยุ่นและบำรุงรักษาได้ง่าย
