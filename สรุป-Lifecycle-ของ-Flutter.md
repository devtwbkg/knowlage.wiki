# สรุป Lifecycle ของ Flutter

## สารบัญ
1. [Application Lifecycle](#application-lifecycle)
2. [Widget Lifecycle](#widget-lifecycle)
   - [StatelessWidget](#statelesswidget)
   - [StatefulWidget](#statefulwidget)
3. [Mounted State](#mounted-state)
4. [Navigation Lifecycle](#navigation-lifecycle)
5. [Render Lifecycle](#render-lifecycle)
6. [BuildContext Lifecycle](#buildcontext-lifecycle)
7. [แนวทางปฏิบัติที่ดี](#best-practices)
8. [ตัวอย่างโค้ดแสดง Lifecycle ครบถ้วน](#full-lifecycle-example)

---

## Application Lifecycle {#application-lifecycle}

Application lifecycle จัดการวงจรชีวิตของแอปพลิเคชันทั้งหมด ติดตามได้ผ่าน `WidgetsBindingObserver`:

### สถานะหลัก:
- **inactive**: แอปพลิเคชันกำลังทำงานแต่ไม่ได้รับ input (เช่น เมื่อมีการโทรเข้า)
- **paused**: แอปพลิเคชันไม่มองเห็นและทำงานในพื้นหลัง (เมื่อผู้ใช้สลับไปแอปอื่น)
- **resumed**: แอปพลิเคชันมองเห็นและตอบสนองต่อ input
- **detached**: แอปพลิเคชันยังทำงานแต่แยกออกจาก UI (ใช้ในสถานการณ์เฉพาะ)

### การใช้งาน:
```dart
class MyAppState extends State<MyApp> with WidgetsBindingObserver {
  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    switch (state) {
      case AppLifecycleState.resumed:
        // แอปกลับมาทำงานในหน้าจอและพร้อมรับ input
        break;
      case AppLifecycleState.inactive:
        // แอปมองเห็นแต่ไม่รับ input
        break;
      case AppLifecycleState.paused:
        // แอปทำงานเบื้องหลัง
        break;
      case AppLifecycleState.detached:
        // แอปถูกแยกออกจาก UI โดยสมบูรณ์
        break;
    }
  }
}
```

---

## Widget Lifecycle {#widget-lifecycle}

Flutter มี widget หลักสองประเภทที่มี lifecycle ต่างกัน:

### StatelessWidget {#statelesswidget}

มี lifecycle ที่ง่ายกว่า เนื่องจากไม่มีการเก็บสถานะ:
1. **constructor** - สร้าง instance ของ widget
2. **build** - สร้าง UI ของ widget

```dart
class MyStatelessWidget extends StatelessWidget {
  final String data;
  
  const MyStatelessWidget({Key? key, required this.data}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return Text(data);
  }
}
```

### StatefulWidget {#statefulwidget}

มี lifecycle ที่ซับซ้อนกว่าเพราะต้องจัดการสถานะภายใน:

#### 1. constructor
สร้าง instance ของ widget
```dart
MyStatefulWidget({Key? key, required this.data}) : super(key: key);
```

#### 2. createState()
สร้าง State object ที่เกี่ยวข้อง
```dart
@override
_MyStatefulWidgetState createState() => _MyStatefulWidgetState();
```

#### 3. initState()
- เรียกเมื่อ widget ถูกเพิ่มเข้าไปใน widget tree ครั้งแรก
- ใช้สำหรับตั้งค่าเริ่มต้น, เริ่มต้น animations, subscriptions, controllers
- เรียกเพียงครั้งเดียวตลอดอายุของ State
- ต้องเรียก `super.initState()` ก่อนทำอย่างอื่น
```dart
@override
void initState() {
  super.initState();
  // ตั้งค่าเริ่มต้น
  _controller = TextEditingController();
}
```

#### 4. didChangeDependencies()
- เรียกหลัง initState และเมื่อ dependencies เปลี่ยน
- เรียกเมื่อ InheritedWidget ที่ widget นี้ขึ้นอยู่มีการเปลี่ยนแปลง
- เหมาะสำหรับการทำงานที่ต้องการ BuildContext ที่สมบูรณ์
- อาจถูกเรียกหลายครั้ง
```dart
@override
void didChangeDependencies() {
  super.didChangeDependencies();
  // เข้าถึง InheritedWidget หรือทำงานที่ต้องการ BuildContext
  _theme = Theme.of(context);
}
```

#### 5. build()
- สร้าง UI ของ widget
- เรียกทุกครั้งที่ widget ต้องวาดใหม่
- ควรเป็น pure function ไม่ควรเปลี่ยน state ภายใน
- ถูกเรียกบ่อยที่สุดในช่วง lifecycle
```dart
@override
Widget build(BuildContext context) {
  return Container(
    child: Text(widget.data),
  );
}
```

#### 6. didUpdateWidget(oldWidget)
- เรียกเมื่อ parent widget สร้าง instance ใหม่ของ widget นี้
- ถูกเรียกเมื่อ configuration หรือ parameters ของ widget เปลี่ยน
- ช่วยให้คุณเปรียบเทียบ widget เก่ากับใหม่และอัพเดท state ตามความเหมาะสม
```dart
@override
void didUpdateWidget(MyStatefulWidget oldWidget) {
  super.didUpdateWidget(oldWidget);
  if (widget.data != oldWidget.data) {
    // ทำอะไรบางอย่างเมื่อข้อมูลเปลี่ยน
  }
}
```

#### 7. setState()
- ไม่ใช่ method ใน lifecycle แต่เป็นวิธีบอก Flutter ให้สร้าง widget ใหม่
- เมื่อเรียก มันจะทำให้เกิดการเรียก build() ในรอบการ render ถัดไป
```dart
void updateData() {
  setState(() {
    _counter++;
  });
}
```

#### 8. deactivate()
- เรียกเมื่อ State ถูกนำออกจาก widget tree
- อาจถูกใส่เข้าไปใหม่ในรอบการ build เดียวกัน
- ถูกเรียกน้อยกว่า method อื่นๆ
```dart
@override
void deactivate() {
  // ทำอะไรบางอย่างเมื่อ widget ถูกนำออกจาก tree ชั่วคราว
  super.deactivate();
}
```

#### 9. dispose()
- เรียกเมื่อ State object ถูกนำออกจาก widget tree อย่างถาวร
- ใช้สำหรับการทำความสะอาด: ยกเลิก subscriptions, ปิด streams, หยุด animations
- ปล่อย resources ที่ถูกจองไว้ใน initState
- เรียก `super.dispose()` ในตอนท้ายของ method
```dart
@override
void dispose() {
  _controller.dispose();
  _subscription.cancel();
  super.dispose();
}
```

---

## Mounted State {#mounted-state}

**mounted** เป็น boolean property ของ State ที่บอกว่า State object ยังคงอยู่ใน widget tree หรือไม่:
- **true** - State ยังคงอยู่ใน widget tree และสามารถเรียก setState ได้
- **false** - State ถูกลบออกจาก widget tree และเรียก setState ไม่ได้

ควรตรวจสอบค่านี้ก่อนเรียก setState ในกรณีที่ใช้ async operations:

```dart
Future<void> fetchData() async {
  final result = await api.getData();
  if (mounted) {
    setState(() {
      _data = result;
    });
  }
}
```

---

## Navigation Lifecycle {#navigation-lifecycle}

เมื่อใช้การนำทางในแอป Flutter, widget มีการเปลี่ยน lifecycle เมื่อหน้าจอถูกผลัก (push) หรือดึงออก (pop):

### ใน Navigator:
- **Push** - widget ใหม่ถูกสร้างและผ่านกระบวนการ lifecycle ตั้งแต่ initState
  ```dart
  Navigator.push(
    context,
    MaterialPageRoute(builder: (context) => SecondScreen()),
  );
  ```
- **Pop** - widget ปัจจุบันเรียก deactivate และ dispose
  ```dart
  Navigator.pop(context);
  ```

### การจัดการสถานะระหว่างหน้าจอ:
```dart
// ส่ง callback กลับไปหน้าก่อนหน้า
void _selectItem(Item item) {
  Navigator.pop(context, item);
}

// รับค่าที่ส่งกลับมา
Future<void> _navigateToDetails() async {
  final result = await Navigator.push(
    context,
    MaterialPageRoute(builder: (context) => DetailScreen()),
  );
  
  if (result != null && mounted) {
    setState(() {
      _selectedItem = result;
    });
  }
}
```

---

## Render Lifecycle {#render-lifecycle}

การ render widget ใน Flutter มีขั้นตอนดังนี้:

1. **Layout phase** - คำนวณขนาดและตำแหน่งของ widget
   - เริ่มจาก parent widget กำหนดข้อจำกัด (constraints) ให้ child widgets
   - Child widgets บอกขนาดที่ต้องการภายใต้ข้อจำกัดนั้น
   - Parent กำหนดตำแหน่งที่แน่นอนให้ child

2. **Paint phase** - วาด widget ลงบน canvas
   - Widget จะถูกวาดตามลำดับใน widget tree
   - ใช้ CustomPainter เพื่อควบคุมการวาดเองได้

3. **Composition phase** - รวม layers เข้าด้วยกันเพื่อสร้างภาพสุดท้าย
   - Flutter engine รวม layers ที่ต่างกันเป็นภาพเดียว
   - ส่งไปยัง GPU เพื่อแสดงผล

ตัวอย่างการใช้ LayoutBuilder เพื่อตรวจสอบ constraints:
```dart
LayoutBuilder(
  builder: (BuildContext context, BoxConstraints constraints) {
    if (constraints.maxWidth > 600) {
      return WideLayout();
    } else {
      return NarrowLayout();
    }
  },
)
```

---

## BuildContext Lifecycle {#buildcontext-lifecycle}

BuildContext เชื่อมโยงกับตำแหน่งของ widget ใน widget tree:

- **อายุการใช้งาน**: 
  - มีอยู่ตราบใดที่ widget ยังอยู่ใน tree
  - ถูกทำลายเมื่อ widget ถูกลบ

- **การใช้งาน**:
  - เข้าถึง Theme: `Theme.of(context)`
  - เข้าถึง MediaQuery: `MediaQuery.of(context).size`
  - เข้าถึง InheritedWidgets: `Provider.of<MyModel>(context)`
  - เรียกใช้ Navigator: `Navigator.of(context).push(...)`

- **ข้อควรระวัง**:
  - ระวังการใช้ BuildContext หลังจาก widget ถูกลบออกจาก tree
  - ใช้ BuildContext ที่ถูกต้องในกรณีที่มี multiple contexts

---

## แนวทางปฏิบัติที่ดี {#best-practices}

### การใช้ Lifecycle Methods:
- **initState**: 
  - ใช้สำหรับการตั้งค่าเริ่มต้น
  - สร้าง controllers, animations
  - เริ่มต้น timers, subscriptions

- **didChangeDependencies**: 
  - ใช้สำหรับการเริ่มต้นที่ต้องการ BuildContext
  - โหลดข้อมูลที่ขึ้นกับ InheritedWidget
  - เริ่มต้น network requests ที่ใช้ context

- **build**: 
  - เขียนให้เป็น pure function
  - หลีกเลี่ยง side effects
  - แยก UI logic ออกจาก business logic

- **didUpdateWidget**: 
  - อัพเดท state เมื่อ configuration เปลี่ยน
  - อัพเดท controllers เมื่อ properties เปลี่ยน

- **dispose**: 
  - ทำความสะอาดทรัพยากรทั้งหมด
  - ยกเลิก timers, subscriptions
  - ปิด controllers, animations

### ข้อควรระวัง:
- หลีกเลี่ยงการเรียก setState ใน build
- ไม่ควรทำ heavy operations ใน build เพราะมันถูกเรียกบ่อย
- ใช้ FutureBuilder หรือ StreamBuilder แทนการจัดการ async operations เอง
- เช็ค mounted state ก่อนเรียก setState หลังจาก async operations
- หลีกเลี่ยงการเปลี่ยน state ใน didChangeDependencies โดยไม่จำเป็น

### การจัดการ Performance:
- ใช้ const constructors เมื่อเป็นไปได้
- แยก stateful widgets ให้เล็กที่สุดเท่าที่เป็นไปได้
- ใช้ RepaintBoundary เพื่อจำกัดการวาดใหม่
- ใช้ ListView.builder แทน ListView สำหรับลิสต์ยาว

---

## ตัวอย่างโค้ดแสดง Lifecycle ครบถ้วน {#full-lifecycle-example}

```dart
import 'dart:async';
import 'package:flutter/material.dart';

class LifecyclePage extends StatefulWidget {
  final String title;
  
  const LifecyclePage({Key? key, required this.title}) : super(key: key);
  
  @override
  _LifecyclePageState createState() {
    print('1. createState');
    return _LifecyclePageState();
  }
}

class _LifecyclePageState extends State<LifecyclePage> with WidgetsBindingObserver {
  late String _data;
  late StreamSubscription _subscription;
  late TextEditingController _controller;
  bool _isLoading = false;
  
  @override
  void initState() {
    super.initState();
    print('2. initState');
    
    // สร้าง controllers และเริ่มต้นค่า
    _data = "Initial data";
    _controller = TextEditingController(text: _data);
    
    // สมัครรับการติดตาม application lifecycle
    WidgetsBinding.instance.addObserver(this);
    
    // เริ่มต้น stream subscription
    _subscription = Stream.periodic(Duration(seconds: 5)).listen((_) {
      _refreshData();
    });
    
    // สร้าง Future สำหรับการโหลดข้อมูลเริ่มต้น
    Future.delayed(Duration.zero, () {
      _loadInitialData();
    });
  }
  
  Future<void> _loadInitialData() async {
    if (!mounted) return;
    
    setState(() {
      _isLoading = true;
    });
    
    try {
      // จำลองการโหลดข้อมูล
      await Future.delayed(Duration(seconds: 2));
      final newData = "Data loaded at ${DateTime.now()}";
      
      if (mounted) {
        setState(() {
          _data = newData;
          _isLoading = false;
        });
      }
    } catch (e) {
      if (mounted) {
        setState(() {
          _isLoading = false;
        });
      }
    }
  }
  
  Future<void> _refreshData() async {
    if (!mounted) return;
    
    try {
      // จำลองการรีเฟรชข้อมูล
      await Future.delayed(Duration(seconds: 1));
      final newData = "Data refreshed at ${DateTime.now()}";
      
      if (mounted) {
        setState(() {
          _data = newData;
        });
        _controller.text = _data;
      }
    } catch (e) {
      // จัดการข้อผิดพลาด
    }
  }
  
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    print('3. didChangeDependencies');
    
    // เข้าถึง inherited widgets หรือ context-dependent resources
    final mediaQuery = MediaQuery.of(context);
    final theme = Theme.of(context);
    
    print('Screen width: ${mediaQuery.size.width}');
    print('Primary color: ${theme.primaryColor}');
  }
  
  @override
  void didUpdateWidget(LifecyclePage oldWidget) {
    super.didUpdateWidget(oldWidget);
    print('4. didUpdateWidget');
    print('Old title: ${oldWidget.title}');
    print('New title: ${widget.title}');
    
    if (widget.title != oldWidget.title) {
      // ทำบางอย่างเมื่อ title เปลี่ยน
      print('Title changed, updating UI...');
    }
  }
  
  @override
  Widget build(BuildContext context) {
    print('5. build');
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            if (_isLoading)
              CircularProgressIndicator()
            else
              Text(
                _data,
                style: Theme.of(context).textTheme.headline6,
              ),
            SizedBox(height: 20),
            TextField(
              controller: _controller,
              decoration: InputDecoration(
                border: OutlineInputBorder(),
                labelText: 'Edit Data',
              ),
              onChanged: (value) {
                setState(() {
                  _data = value;
                });
              },
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: _refreshData,
              child: Text('Refresh Data'),
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (context) => LifecyclePage(
                      title: 'New Page ${DateTime.now()}',
                    ),
                  ),
                );
              },
              child: Text('Navigate to new page'),
            ),
          ],
        ),
      ),
    );
  }
  
  @override
  void deactivate() {
    print('6. deactivate');
    super.deactivate();
    // ทำอะไรบางอย่างเมื่อ widget ถูกนำออกจาก tree ชั่วคราว
  }
  
  @override
  void dispose() {
    print('7. dispose');
    
    // ทำความสะอาดทรัพยากรทั้งหมด
    _controller.dispose();
    _subscription.cancel();
    WidgetsBinding.instance.removeObserver(this);
    
    super.dispose();
  }
  
  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    print('AppLifecycleState changed to: $state');
    
    switch (state) {
      case AppLifecycleState.resumed:
        // แอปพลิเคชันถูกแสดงในหน้าจอและพร้อมรับ input
        _refreshData();
        break;
      case AppLifecycleState.inactive:
        // แอปพลิเคชันทำงานแต่ไม่รับ input
        // เช่น เมื่อมีการโทรเข้า
        break;
      case AppLifecycleState.paused:
        // แอปพลิเคชันไม่มองเห็นและทำงานในพื้นหลัง
        // เช่น ผู้ใช้สลับไปแอปอื่น
        break;
      case AppLifecycleState.detached:
        // แอปพลิเคชันยังทำงานแต่แยกออกจาก UI โดยสมบูรณ์
        break;
    }
  }
}
```

---

## สรุป

เข้าใจ Lifecycle ของ Flutter เป็นสิ่งสำคัญในการพัฒนาแอปพลิเคชันที่มีประสิทธิภาพและไม่มี memory leaks ดังนี้:

1. **Application Lifecycle**: ติดตามสถานะของแอปทั้งหมด (inactive, paused, resumed, detached)
2. **Widget Lifecycle**: 
   - StatelessWidget: มีเพียง constructor และ build
   - StatefulWidget: มีขั้นตอนซับซ้อนตั้งแต่ createState, initState, didChangeDependencies, build, didUpdateWidget, deactivate ถึง dispose
3. **Mounted State**: ตรวจสอบว่า widget ยังคงอยู่ใน tree หรือไม่ก่อนเรียก setState
4. **Navigation Lifecycle**: เข้าใจการเปลี่ยนแปลงเมื่อ push หรือ pop หน้าจอ
5. **Render Lifecycle**: รู้ขั้นตอนการ layout, paint และ composition
6. **BuildContext Lifecycle**: เข้าใจการใช้งาน BuildContext ที่ถูกต้อง
7. **Best Practices**: ปฏิบัติตามแนวทางที่ดีในการใช้ lifecycle methods

การเข้าใจ lifecycle เหล่านี้จะช่วยให้คุณจัดการทรัพยากรได้อย่างเหมาะสม หลีกเลี่ยงข้อผิดพลาดทั่วไป และพัฒนาแอปพลิเคชัน Flutter ที่มีประสิทธิภาพสูง
