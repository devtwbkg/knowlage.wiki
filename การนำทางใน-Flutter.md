# การนำทางใน Flutter

## สารบัญ

- [บทนำ](#บทนำ)
- [การนำทางพื้นฐาน](#การนำทางพื้นฐาน)
  - [การใช้ Navigator](#การใช้-navigator)
  - [การนำทางไปยังหน้าใหม่](#การนำทางไปยังหน้าใหม่)
  - [การกลับสู่หน้าก่อนหน้า](#การกลับสู่หน้าก่อนหน้า)
  - [การส่งข้อมูลระหว่างหน้า](#การส่งข้อมูลระหว่างหน้า)
  - [การรับข้อมูลคืนจากหน้าถัดไป](#การรับข้อมูลคืนจากหน้าถัดไป)
- [Named Routes](#named-routes)
  - [การกำหนด Named Routes](#การกำหนด-named-routes)
  - [การนำทางด้วย Named Routes](#การนำทางด้วย-named-routes)
  - [การส่งพารามิเตอร์ใน Named Routes](#การส่งพารามิเตอร์ใน-named-routes)
  - [การรับพารามิเตอร์จาก Named Routes](#การรับพารามิเตอร์จาก-named-routes)
- [Navigator 2.0 (Declarative API)](#navigator-20-declarative-api)
  - [แนวคิดหลักของ Navigator 2.0](#แนวคิดหลักของ-navigator-20)
  - [การใช้ Router](#การใช้-router)
  - [การจัดการสถานะของเส้นทาง](#การจัดการสถานะของเส้นทาง)
  - [การกำหนดเส้นทางแบบ Declarative](#การกำหนดเส้นทางแบบ-declarative)
- [การจัดการ Deep Links](#การจัดการ-deep-links)
  - [การตั้งค่า Deep Links](#การตั้งค่า-deep-links)
  - [การจัดการ Deep Links ด้วย Navigator 1.0](#การจัดการ-deep-links-ด้วย-navigator-10)
  - [การจัดการ Deep Links ด้วย Navigator 2.0](#การจัดการ-deep-links-ด้วย-navigator-20)
- [แพ็คเกจการนำทางที่ได้รับความนิยม](#แพ็คเกจการนำทางที่ได้รับความนิยม)
  - [Auto Route](#auto-route)
  - [Go Router](#go-router)
  - [GetX](#getx)
- [รูปแบบและเทคนิคการนำทาง](#รูปแบบและเทคนิคการนำทาง)
  - [การแสดงหน้า Dialog](#การแสดงหน้า-dialog)
  - [การแสดงหน้า Bottom Sheet](#การแสดงหน้า-bottom-sheet)
  - [การใช้ Tab Navigation](#การใช้-tab-navigation)
  - [การใช้ Drawer Navigation](#การใช้-drawer-navigation)
- [แนวทางปฏิบัติที่ดี](#แนวทางปฏิบัติที่ดี)
  - [การออกแบบโครงสร้างการนำทาง](#การออกแบบโครงสร้างการนำทาง)
  - [การจัดการกับ Back Button](#การจัดการกับ-back-button)
  - [การทำ Transition Animations](#การทำ-transition-animations)
- [ตัวอย่างโปรเจ็กต์](#ตัวอย่างโปรเจ็กต์)
- [สรุป](#สรุป)

## บทนำ

การนำทาง (Navigation) เป็นส่วนสำคัญของทุกแอปพลิเคชัน เพราะช่วยให้ผู้ใช้สามารถเข้าถึงหน้าจอและฟีเจอร์ต่างๆ ได้ใน Flutter มีหลายวิธีในการจัดการการนำทาง ตั้งแต่วิธีพื้นฐานไปจนถึงวิธีที่ซับซ้อนและยืดหยุ่นมากขึ้น

ในเอกสารนี้ เราจะเรียนรู้วิธีการนำทางต่างๆ ใน Flutter เริ่มตั้งแต่การใช้ Navigator พื้นฐาน ไปจนถึงการใช้ Navigator 2.0 และแพ็คเกจการนำทางที่ได้รับความนิยม

## การนำทางพื้นฐาน

### การใช้ Navigator

ใน Flutter การนำทางพื้นฐานทำงานผ่านคลาส `Navigator` ซึ่งจัดการ "stack" ของหน้าจอ (screens) ที่เรียกว่า "routes" คุณสามารถ push หน้าใหม่เข้าไปในสแตก หรือ pop หน้าปัจจุบันออกจากสแตก เพื่อกลับไปยังหน้าก่อนหน้า

ก่อนที่จะเริ่มใช้ Navigator คุณควรตรวจสอบว่ามี `MaterialApp` หรือ `CupertinoApp` เป็นส่วนประกอบหลักของแอป เพราะทั้งสองคลาสนี้จะสร้าง Navigator โดยอัตโนมัติ:

```dart
void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'การสาธิตการนำทาง',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: HomeScreen(), // หน้าแรกของแอป
    );
  }
}
```

### การนำทางไปยังหน้าใหม่

เมื่อต้องการนำทางไปยังหน้าใหม่ คุณสามารถใช้ `Navigator.push()` โดยระบุ `BuildContext` และเส้นทาง (Route) ที่ต้องการไป:

```dart
// หน้าแรก (HomeScreen)
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('หน้าแรก'),
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // นำทางไปยังหน้าที่สอง
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => SecondScreen()),
            );
          },
          child: Text('ไปยังหน้าที่สอง'),
        ),
      ),
    );
  }
}

// หน้าที่สอง (SecondScreen)
class SecondScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('หน้าที่สอง'),
      ),
      body: Center(
        child: Text('นี่คือหน้าที่สอง'),
      ),
    );
  }
}
```

ในตัวอย่างข้างต้น เมื่อผู้ใช้กดปุ่ม "ไปยังหน้าที่สอง" แอปจะนำทางไปยัง `SecondScreen` โดยใช้ `MaterialPageRoute` ซึ่งจะสร้างการเปลี่ยนหน้าจอแบบ Material Design

### การกลับสู่หน้าก่อนหน้า

เมื่อต้องการกลับไปยังหน้าก่อนหน้า คุณสามารถใช้ `Navigator.pop()`:

```dart
class SecondScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('หน้าที่สอง'),
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // กลับไปยังหน้าแรก
            Navigator.pop(context);
          },
          child: Text('กลับไปยังหน้าแรก'),
        ),
      ),
    );
  }
}
```

นอกจากนี้ ปุ่มย้อนกลับใน AppBar จะเรียก `Navigator.pop()` โดยอัตโนมัติ และสำหรับอุปกรณ์ Android ปุ่ม Back ของระบบก็จะทำงานในลักษณะเดียวกัน

### การส่งข้อมูลระหว่างหน้า

บ่อยครั้งที่เราต้องการส่งข้อมูลระหว่างหน้าจอ วิธีที่ง่ายที่สุดคือการส่งข้อมูลผ่านคอนสตรักเตอร์ของหน้าปลายทาง:

```dart
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('หน้าแรก'),
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // ส่งข้อมูลไปยังหน้าที่สอง
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => DetailScreen(
                  title: 'รายละเอียดสินค้า',
                  id: 123,
                ),
              ),
            );
          },
          child: Text('ดูรายละเอียด'),
        ),
      ),
    );
  }
}

class DetailScreen extends StatelessWidget {
  final String title;
  final int id;

  // รับข้อมูลผ่านคอนสตรักเตอร์
  DetailScreen({required this.title, required this.id});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: Center(
        child: Text('รหัสสินค้า: $id'),
      ),
    );
  }
}
```

### การรับข้อมูลคืนจากหน้าถัดไป

บางครั้งเราอาจต้องการรับข้อมูลกลับจากหน้าที่นำทางไป เช่น เมื่อผู้ใช้เลือกรายการจากรายการ หรือกรอกแบบฟอร์ม เราสามารถใช้ `Navigator.push()` ซึ่งคืนค่า `Future` ที่จะสำเร็จเมื่อมีการเรียก `Navigator.pop()` พร้อมส่งข้อมูลกลับ:

```dart
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('หน้าแรก'),
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: () async {
            // รอข้อมูลจากหน้าเลือกสี
            final result = await Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => ColorSelectionScreen()),
            );

            // แสดงข้อมูลที่ได้รับกลับมา
            if (result != null) {
              ScaffoldMessenger.of(context).showSnackBar(
                SnackBar(content: Text('คุณเลือกสี: $result')),
              );
            }
          },
          child: Text('เลือกสี'),
        ),
      ),
    );
  }
}

class ColorSelectionScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('เลือกสี'),
      ),
      body: Column(
        children: [
          ListTile(
            title: Text('แดง'),
            onTap: () {
              // ส่งข้อมูลกลับไปยังหน้าแรก
              Navigator.pop(context, 'แดง');
            },
          ),
          ListTile(
            title: Text('เขียว'),
            onTap: () {
              Navigator.pop(context, 'เขียว');
            },
          ),
          ListTile(
            title: Text('น้ำเงิน'),
            onTap: () {
              Navigator.pop(context, 'น้ำเงิน');
            },
          ),
        ],
      ),
    );
  }
}
```

## Named Routes

ในแอปพลิเคชันขนาดใหญ่ การใช้ `Navigator.push()` โดยตรงอาจทำให้โค้ดยากต่อการจัดการ Flutter จึงมีระบบ Named Routes ที่ช่วยให้คุณกำหนดเส้นทางทั้งหมดในที่เดียว และอ้างถึงด้วยชื่อแทนการสร้าง Widget โดยตรง

### การกำหนด Named Routes

คุณสามารถกำหนด Named Routes ใน `MaterialApp` ดังนี้:

```dart
void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'การสาธิต Named Routes',
      initialRoute: '/', // เส้นทางเริ่มต้น
      routes: {
        '/': (context) => HomeScreen(),
        '/second': (context) => SecondScreen(),
        '/details': (context) => DetailScreen(),
        '/settings': (context) => SettingsScreen(),
      },
    );
  }
}
```

### การนำทางด้วย Named Routes

เมื่อกำหนด Named Routes แล้ว คุณสามารถใช้ `Navigator.pushNamed()` เพื่อนำทาง:

```dart
ElevatedButton(
  onPressed: () {
    Navigator.pushNamed(context, '/second');
  },
  child: Text('ไปยังหน้าที่สอง'),
)
```

และใช้ `Navigator.pop()` เพื่อกลับไปยังหน้าก่อนหน้าเช่นเดิม:

```dart
ElevatedButton(
  onPressed: () {
    Navigator.pop(context);
  },
  child: Text('กลับไปยังหน้าแรก'),
)
```

### การส่งพารามิเตอร์ใน Named Routes

คุณสามารถส่งพารามิเตอร์ไปกับ Named Routes โดยใช้ `arguments`:

```dart
// การส่งพารามิเตอร์
Navigator.pushNamed(
  context,
  '/details',
  arguments: {
    'id': 123,
    'title': 'รายละเอียดสินค้า',
  },
);
```

### การรับพารามิเตอร์จาก Named Routes

ในหน้าปลายทาง คุณสามารถรับพารามิเตอร์ได้ดังนี้:

```dart
class DetailScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // รับพารามิเตอร์จาก route
    final args = ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
    
    final id = args['id'];
    final title = args['title'];
    
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: Center(
        child: Text('รหัสสินค้า: $id'),
      ),
    );
  }
}
```

นอกจากนี้ คุณยังสามารถใช้ `onGenerateRoute` สำหรับการจัดการเส้นทางที่ซับซ้อนขึ้น:

```dart
MaterialApp(
  onGenerateRoute: (settings) {
    if (settings.name == '/details') {
      final args = settings.arguments as Map<String, dynamic>;
      return MaterialPageRoute(
        builder: (context) {
          return DetailScreen(
            title: args['title'],
            id: args['id'],
          );
        },
      );
    }
    // กรณีไม่พบเส้นทาง
    return MaterialPageRoute(builder: (context) => NotFoundScreen());
  },
)
```

## Navigator 2.0 (Declarative API)

Navigator 2.0 (หรือ Router API) เป็น API แบบ Declarative ที่แนะนำใน Flutter 1.22 เพื่อแก้ไขข้อจำกัดของ Navigator 1.0 เช่น การจัดการ Deep Links และการซิงค์เส้นทางกับ URL ใน Web

### แนวคิดหลักของ Navigator 2.0

Navigator 2.0 ใช้แนวคิด Declarative ซึ่งแตกต่างจาก Navigator 1.0 ที่เป็น Imperative:
- **Imperative (Navigator 1.0)**: คุณบอกให้ Navigator ทำอะไร (push, pop, etc.)
- **Declarative (Navigator 2.0)**: คุณบอกว่าคุณต้องการให้ Navigator เป็นอย่างไร (มีเส้นทางอะไรบ้าง)

### การใช้ Router

Navigator 2.0 ใช้ `Router` และ `RouteInformationParser` และ `RouterDelegate` ในการจัดการเส้นทาง:

```dart
void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Navigator 2.0 Demo',
      routeInformationParser: MyRouteInformationParser(),
      routerDelegate: MyRouterDelegate(),
    );
  }
}
```

### การจัดการสถานะของเส้นทาง

คุณจะต้องสร้างคลาสสำหรับจัดการสถานะของเส้นทาง:

```dart
// ข้อมูลเส้นทาง
class MyRoutePath {
  final String? id;
  final bool isUnknown;

  MyRoutePath.home()
      : id = null,
        isUnknown = false;

  MyRoutePath.details(this.id) : isUnknown = false;

  MyRoutePath.unknown()
      : id = null,
        isUnknown = true;

  bool get isHomePage => id == null;

  bool get isDetailsPage => id != null;
}
```

### การกำหนดเส้นทางแบบ Declarative

จากนั้นคุณจะต้องสร้าง `RouteInformationParser` และ `RouterDelegate`:

```dart
// อ่านข้อมูลจาก URL
class MyRouteInformationParser extends RouteInformationParser<MyRoutePath> {
  @override
  Future<MyRoutePath> parseRouteInformation(
      RouteInformation routeInformation) async {
    final uri = Uri.parse(routeInformation.location!);
    
    // Handle '/'
    if (uri.pathSegments.isEmpty) {
      return MyRoutePath.home();
    }

    // Handle '/details/:id'
    if (uri.pathSegments.length == 2 &&
        uri.pathSegments[0] == 'details') {
      var id = uri.pathSegments[1];
      return MyRoutePath.details(id);
    }

    // Handle unknown routes
    return MyRoutePath.unknown();
  }

  @override
  RouteInformation? restoreRouteInformation(MyRoutePath configuration) {
    if (configuration.isUnknown) {
      return RouteInformation(location: '/404');
    }
    if (configuration.isHomePage) {
      return RouteInformation(location: '/');
    }
    if (configuration.isDetailsPage) {
      return RouteInformation(location: '/details/${configuration.id}');
    }
    return null;
  }
}

// จัดการสถานะเส้นทางและสร้าง UI
class MyRouterDelegate extends RouterDelegate<MyRoutePath>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<MyRoutePath> {
  @override
  final GlobalKey<NavigatorState> navigatorKey;

  String? _selectedId;
  bool _show404 = false;

  MyRouterDelegate() : navigatorKey = GlobalKey<NavigatorState>();

  @override
  MyRoutePath get currentConfiguration {
    if (_show404) {
      return MyRoutePath.unknown();
    }
    if (_selectedId == null) {
      return MyRoutePath.home();
    }
    return MyRoutePath.details(_selectedId!);
  }

  @override
  Widget build(BuildContext context) {
    return Navigator(
      key: navigatorKey,
      pages: [
        MaterialPage(
          key: ValueKey('HomePage'),
          child: HomeScreen(
            onTapped: _handleItemTapped,
          ),
        ),
        if (_show404)
          MaterialPage(
            key: ValueKey('UnknownPage'),
            child: UnknownScreen(),
          )
        else if (_selectedId != null)
          MaterialPage(
            key: ValueKey('DetailsPage-$_selectedId'),
            child: DetailScreen(id: _selectedId!),
          ),
      ],
      onPopPage: (route, result) {
        if (!route.didPop(result)) {
          return false;
        }

        // ปรับสถานะเมื่อ pop
        _selectedId = null;
        _show404 = false;
        notifyListeners();

        return true;
      },
    );
  }

  @override
  Future<void> setNewRoutePath(MyRoutePath configuration) async {
    if (configuration.isUnknown) {
      _selectedId = null;
      _show404 = true;
      return;
    }

    if (configuration.isDetailsPage) {
      _selectedId = configuration.id;
    } else {
      _selectedId = null;
    }

    _show404 = false;
  }

  void _handleItemTapped(String id) {
    _selectedId = id;
    notifyListeners();
  }
}

// หน้าแรก
class HomeScreen extends StatelessWidget {
  final Function(String) onTapped;

  HomeScreen({required this.onTapped});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('หน้าแรก')),
      body: ListView(
        children: [
          ListTile(
            title: Text('รายการที่ 1'),
            onTap: () => onTapped('1'),
          ),
          ListTile(
            title: Text('รายการที่ 2'),
            onTap: () => onTapped('2'),
          ),
        ],
      ),
    );
  }
}

// หน้ารายละเอียด
class DetailScreen extends StatelessWidget {
  final String id;

  DetailScreen({required this.id});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('รายละเอียด')),
      body: Center(
        child: Text('แสดงรายละเอียดของรายการ $id'),
      ),
    );
  }
}

// หน้าไม่พบ
class UnknownScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('ไม่พบหน้า')),
      body: Center(
        child: Text('ไม่พบหน้าที่คุณค้นหา'),
      ),
    );
  }
}
```

Navigator 2.0 มีความซับซ้อนมากกว่า Navigator 1.0 แต่มีความยืดหยุ่นและรองรับฟีเจอร์ขั้นสูงได้ดีกว่า เช่น การซิงค์ URL บนเว็บ, การจัดการ Deep Links, และการรีสโตร์สถานะของแอป

## การจัดการ Deep Links

Deep Links คือลิงก์ที่นำผู้ใช้ไปยังหน้าหรือข้อมูลเฉพาะในแอปโดยตรง แทนที่จะเปิดหน้าแรกของแอป

### การตั้งค่า Deep Links

#### สำหรับ Android

แก้ไขไฟล์ `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest ...>
  <application ...>
    <activity ...>
      <!-- Deep Links -->
      <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <!-- ตัวกรอง URL scheme -->
        <data android:scheme="myapp" android:host="open" />
      </intent-filter>
      
      <!-- App Links (สำหรับลิงก์บนเว็บ) -->
      <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="example.com" />
      </intent-filter>
    </activity>
  </application>
</manifest>
```

#### สำหรับ iOS

แก้ไขไฟล์ `ios/Runner/Info.plist`:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleTypeRole</key>
    <string>Editor</string>
    <key>CFBundleURLName</key>
    <string>com.example.myapp</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>myapp</string>
    </array>
  </dict>
</array>
```

### การจัดการ Deep Links ด้วย Navigator 1.0


คุณสามารถใช้แพ็คเกจ `uni_links` เพื่อจัดการ Deep Links ใน Navigator 1.0:

```dart
import 'package:uni_links/uni_links.dart';

// ฟังก์ชันเริ่มต้นสำหรับรับ Deep Link
Future<void> initUniLinks(BuildContext context) async {
  // รับ Deep Link เมื่อแอปเปิด
  try {
    final initialLink = await getInitialLink();
    if (initialLink != null) {
      _handleLink(context, initialLink);
    }
  } catch (e) {
    // จัดการข้อผิดพลาด
    print('เกิดข้อผิดพลาดในการรับ initial link: $e');
  }

  // ติดตาม Deep Links ที่มาขณะแอปทำงาน
  linkStream.listen((String? link) {
    if (link != null) {
      _handleLink(context, link);
    }
  }, onError: (e) {
    // จัดการข้อผิดพลาด
    print('เกิดข้อผิดพลาดในการรับ link stream: $e');
  });
}

// จัดการ Deep Link
void _handleLink(BuildContext context, String link) {
  final uri = Uri.parse(link);
  
  // ตัวอย่าง: myapp://open/details/123
  if (uri.pathSegments.length >= 2 && 
      uri.pathSegments[0] == 'details') {
    final id = uri.pathSegments[1];
    
    // นำทางไปยังหน้ารายละเอียด
    Navigator.of(context).pushNamed(
      '/details',
      arguments: {'id': id},
    );
  }
  
  // ตัวอย่าง: myapp://open/search?query=flutter
  else if (uri.pathSegments.length >= 1 && 
           uri.pathSegments[0] == 'search') {
    final query = uri.queryParameters['query'] ?? '';
    
    // นำทางไปยังหน้าค้นหา
    Navigator.of(context).pushNamed(
      '/search',
      arguments: {'query': query},
    );
  }
}
```

คุณควรเรียกใช้ `initUniLinks` ในสถานะเริ่มต้นของแอป (เช่น ใน `initState` ของ `StatefulWidget` หลัก):

```dart
class _MyAppState extends State<MyApp> {
  @override
  void initState() {
    super.initState();
    // เรียกใช้หลังจาก build เสร็จสิ้น
    WidgetsBinding.instance.addPostFrameCallback((_) {
      initUniLinks(context);
    });
  }
  
  // ...
}
```

## การจัดการ Deep Links ด้วย Navigator 2.0

Navigator 2.0 มีความเหมาะสมกับการจัดการ Deep Links มากกว่า เนื่องจากมีการจัดการเส้นทางแบบ Declarative:

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Deep Link Demo',
      routeInformationParser: MyRouteInformationParser(),
      routerDelegate: MyRouterDelegate(),
    );
  }
}

class MyRouterDelegate extends RouterDelegate<MyRoutePath>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<MyRoutePath> {
  @override
  final GlobalKey<NavigatorState> navigatorKey;
  
  String? _selectedDetailId;
  String? _searchQuery;
  bool _isUnknown = false;
  
  MyRouterDelegate() : navigatorKey = GlobalKey<NavigatorState>() {
    // ติดตั้ง Deep Link Listener
    _setupDeepLinkListener();
  }
  
  Future<void> _setupDeepLinkListener() async {
    // รับ Initial Link
    try {
      final initialLink = await getInitialLink();
      if (initialLink != null) {
        _handleDeepLink(initialLink);
      }
    } catch (e) {
      print('Error getting initial link: $e');
    }
    
    // ติดตาม Link Stream
    linkStream.listen((String? link) {
      if (link != null) {
        _handleDeepLink(link);
      }
    }, onError: (e) {
      print('Error in link stream: $e');
    });
  }
  
  void _handleDeepLink(String link) {
    final uri = Uri.parse(link);
    
    // myapp://open/details/123
    if (uri.pathSegments.length >= 2 && uri.pathSegments[0] == 'details') {
      _selectedDetailId = uri.pathSegments[1];
      _searchQuery = null;
      _isUnknown = false;
      notifyListeners();
    }
    // myapp://open/search?query=flutter
    else if (uri.pathSegments.length >= 1 && uri.pathSegments[0] == 'search') {
      _searchQuery = uri.queryParameters['query'] ?? '';
      _selectedDetailId = null;
      _isUnknown = false;
      notifyListeners();
    }
    else {
      _isUnknown = true;
      notifyListeners();
    }
  }
  
  @override
  MyRoutePath get currentConfiguration {
    if (_isUnknown) {
      return MyRoutePath.unknown();
    }
    
    if (_selectedDetailId != null) {
      return MyRoutePath.details(_selectedDetailId!);
    }
    
    if (_searchQuery != null) {
      return MyRoutePath.search(_searchQuery!);
    }
    
    return MyRoutePath.home();
  }
  
  @override
  Widget build(BuildContext context) {
    return Navigator(
      key: navigatorKey,
      pages: [
        // หน้าแรกเสมอ
        MaterialPage(
          key: ValueKey('HomePage'),
          child: HomeScreen(
            onDetailTapped: (id) {
              _selectedDetailId = id;
              _searchQuery = null;
              notifyListeners();
            },
            onSearchTapped: () {
              _searchQuery = '';
              _selectedDetailId = null;
              notifyListeners();
            },
          ),
        ),
        
        // หน้ารายละเอียด (ถ้ามี)
        if (_selectedDetailId != null)
          MaterialPage(
            key: ValueKey('DetailsPage-$_selectedDetailId'),
            child: DetailScreen(id: _selectedDetailId!),
          ),
          
        // หน้าค้นหา (ถ้ามี)
        if (_searchQuery != null)
          MaterialPage(
            key: ValueKey('SearchPage'),
            child: SearchScreen(initialQuery: _searchQuery!),
          ),
          
        // หน้าไม่พบ (ถ้ามี)
        if (_isUnknown)
          MaterialPage(
            key: ValueKey('UnknownPage'),
            child: UnknownScreen(),
          ),
      ],
      onPopPage: (route, result) {
        if (!route.didPop(result)) {
          return false;
        }
        
        // ปรับสถานะเมื่อกด Back
        if (_selectedDetailId != null) {
          _selectedDetailId = null;
        } else if (_searchQuery != null) {
          _searchQuery = null;
        }
        
        notifyListeners();
        return true;
      },
    );
  }
  
  @override
  Future<void> setNewRoutePath(MyRoutePath path) async {
    if (path.isUnknown) {
      _isUnknown = true;
      _selectedDetailId = null;
      _searchQuery = null;
      return;
    }
    
    _isUnknown = false;
    
    if (path.isDetailsPage) {
      _selectedDetailId = path.id;
      _searchQuery = null;
    } else if (path.isSearchPage) {
      _searchQuery = path.searchQuery;
      _selectedDetailId = null;
    } else {
      _selectedDetailId = null;
      _searchQuery = null;
    }
  }
}

// คลาสสำหรับจัดเก็บข้อมูลเส้นทาง
class MyRoutePath {
  final String? id;
  final String? searchQuery;
  final bool isUnknown;
  
  MyRoutePath.home()
      : id = null,
        searchQuery = null,
        isUnknown = false;
  
  MyRoutePath.details(this.id)
      : searchQuery = null,
        isUnknown = false;
  
  MyRoutePath.search(this.searchQuery)
      : id = null,
        isUnknown = false;
  
  MyRoutePath.unknown()
      : id = null,
        searchQuery = null,
        isUnknown = true;
  
  bool get isHomePage => id == null && searchQuery == null && !isUnknown;
  bool get isDetailsPage => id != null;
  bool get isSearchPage => searchQuery != null;
}

// คลาสสำหรับแปลง URL เป็นข้อมูลเส้นทาง
class MyRouteInformationParser extends RouteInformationParser<MyRoutePath> {
  @override
  Future<MyRoutePath> parseRouteInformation(RouteInformation routeInformation) async {
    final uri = Uri.parse(routeInformation.location!);
    
    // Handle '/'
    if (uri.pathSegments.isEmpty) {
      return MyRoutePath.home();
    }
    
    // Handle '/details/:id'
    if (uri.pathSegments.length >= 2 && uri.pathSegments[0] == 'details') {
      final id = uri.pathSegments[1];
      return MyRoutePath.details(id);
    }
    
    // Handle '/search'
    if (uri.pathSegments.length >= 1 && uri.pathSegments[0] == 'search') {
      final query = uri.queryParameters['q'] ?? '';
      return MyRoutePath.search(query);
    }
    
    // Handle unknown routes
    return MyRoutePath.unknown();
  }
  
  @override
  RouteInformation? restoreRouteInformation(MyRoutePath configuration) {
    if (configuration.isUnknown) {
      return RouteInformation(location: '/404');
    }
    
    if (configuration.isHomePage) {
      return RouteInformation(location: '/');
    }
    
    if (configuration.isDetailsPage) {
      return RouteInformation(location: '/details/${configuration.id}');
    }
    
    if (configuration.isSearchPage) {
      return RouteInformation(location: '/search?q=${configuration.searchQuery}');
    }
    
    return null;
  }
}
```

## แพ็คเกจการนำทางที่ได้รับความนิยม

เนื่องจากการใช้ Navigator 2.0 โดยตรงค่อนข้างซับซ้อน จึงมีแพ็คเกจหลายตัวที่ช่วยให้การนำทางง่ายขึ้น

### Auto Route

Auto Route เป็นแพ็คเกจที่ใช้ Code Generation เพื่อสร้างโค้ดสำหรับการนำทางโดยอัตโนมัติ ทำให้เขียนโค้ดน้อยลงและลดโอกาสเกิดข้อผิดพลาด

#### การติดตั้ง

```yaml
dependencies:
  auto_route: ^7.1.0

dev_dependencies:
  auto_route_generator: ^7.0.0
  build_runner: ^2.3.3
```

#### การใช้งาน

1. สร้างไฟล์ `app_router.dart`:

```dart
import 'package:auto_route/auto_route.dart';

@MaterialAutoRouter(
  replaceInRouteName: 'Page,Route',
  routes: <AutoRoute>[
    AutoRoute(page: HomePage, initial: true),
    AutoRoute(page: DetailsPage),
    AutoRoute(page: SearchPage),
    AutoRoute(page: SettingsPage),
  ],
)
class $AppRouter {}
```

2. รันคำสั่งเพื่อสร้างโค้ด:

```bash
flutter pub run build_runner build
```

3. ใช้ Router ที่สร้างขึ้น:

```dart
void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  final _appRouter = AppRouter();

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerDelegate: _appRouter.delegate(),
      routeInformationParser: _appRouter.defaultRouteParser(),
    );
  }
}
```

4. การนำทาง:

```dart
// การนำทางไปยังหน้ารายละเอียด
context.router.push(DetailsRoute(id: '123'));

// การนำทางกลับ
context.router.pop();

// การนำทางไปยังหน้าแรก
context.router.pushAndPopUntil(
  HomeRoute(),
  predicate: (_) => false,
);
```

### Go Router

Go Router เป็นแพ็คเกจที่พัฒนาโดยทีม Flutter เพื่อให้การใช้ Navigator 2.0 ง่ายขึ้น โดยเน้นการจัดการ URL และ Deep Links

#### การติดตั้ง

```yaml
dependencies:
  go_router: ^7.0.1
```

#### การใช้งาน

```dart
final router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => HomeScreen(),
      routes: [
        GoRoute(
          path: 'details/:id',
          builder: (context, state) {
            final id = state.params['id']!;
            return DetailScreen(id: id);
          },
        ),
        GoRoute(
          path: 'search',
          builder: (context, state) {
            final query = state.queryParams['q'] ?? '';
            return SearchScreen(query: query);
          },
        ),
      ],
    ),
  ],
  errorBuilder: (context, state) => ErrorScreen(error: state.error),
);

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routeInformationProvider: router.routeInformationProvider,
      routeInformationParser: router.routeInformationParser,
      routerDelegate: router.routerDelegate,
    );
  }
}
```

การนำทางกับ Go Router:

```dart
// การนำทางไปยังหน้ารายละเอียด
context.go('/details/123');

// หรือใช้ GoRouter โดยตรง
GoRouter.of(context).go('/details/123');

// การนำทางไปยังหน้าค้นหา
context.go('/search?q=flutter');

// การส่งข้อมูลเพิ่มเติม
context.goNamed(
  'details',
  params: {'id': '123'},
  queryParams: {'preview': 'true'},
  extra: {'someData': 'value'},
);
```

### GetX

GetX เป็นแพ็คเกจที่มีฟีเจอร์ครบถ้วนสำหรับการพัฒนา Flutter รวมถึงระบบการนำทางที่ใช้งานง่าย

#### การติดตั้ง

```yaml
dependencies:
  get: ^4.6.5
```

#### การใช้งาน

```dart
void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return GetMaterialApp(
      initialRoute: '/',
      getPages: [
        GetPage(name: '/', page: () => HomeScreen()),
        GetPage(name: '/details/:id', page: () => DetailScreen()),
        GetPage(name: '/search', page: () => SearchScreen()),
      ],
      unknownRoute: GetPage(name: '/404', page: () => NotFoundScreen()),
    );
  }
}
```

การนำทางกับ GetX:

```dart
// การนำทางไปยังหน้ารายละเอียด
Get.toNamed('/details/123');

// การนำทางไปยังหน้าค้นหา
Get.toNamed('/search?query=flutter');

// การส่งข้อมูลพารามิเตอร์
Get.toNamed(
  '/details/123',
  parameters: {'preview': 'true'},
);

// การกลับไปยังหน้าก่อนหน้า
Get.back();

// การนำทางไปยังหน้าแรกและลบทุกหน้าก่อนหน้า
Get.offAllNamed('/');

// การรับพารามิเตอร์ในหน้าปลายทาง
class DetailScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final id = Get.parameters['id'] ?? '';
    final preview = Get.parameters['preview'] == 'true';
    
    return Scaffold(
      appBar: AppBar(title: Text('รายละเอียด')),
      body: Center(
        child: Text('แสดงรายละเอียดของรายการ $id (Preview: $preview)'),
      ),
    );
  }
}
```

## รูปแบบและเทคนิคการนำทาง

### การแสดงหน้า Dialog

นอกจากการนำทางระหว่างหน้าจอแล้ว คุณยังสามารถแสดง Dialog เพื่อโต้ตอบกับผู้ใช้ได้:

```dart
// แสดง AlertDialog พื้นฐาน
Future<void> showMyDialog(BuildContext context) async {
  return showDialog<void>(
    context: context,
    builder: (BuildContext context) {
      return AlertDialog(
        title: Text('แจ้งเตือน'),
        content: Text('นี่คือข้อความแจ้งเตือน'),
        actions: <Widget>[
          TextButton(
            onPressed: () {
              Navigator.of(context).pop();
            },
            child: Text('ตกลง'),
          ),
        ],
      );
    },
  );
}

// แสดง Dialog ที่รับข้อมูลกลับ
Future<String?> showInputDialog(BuildContext context) async {
  final textController = TextEditingController();
  
  return showDialog<String>(
    context: context,
    builder: (BuildContext context) {
      return AlertDialog(
        title: Text('กรอกข้อมูล'),
        content: TextField(
          controller: textController,
          decoration: InputDecoration(hintText: 'กรุณากรอกข้อมูล'),
        ),
        actions: <Widget>[
          TextButton(
            onPressed: () {
              Navigator.of(context).pop();
            },
            child: Text('ยกเลิก'),
          ),
          TextButton(
            onPressed: () {
              Navigator.of(context).pop(textController.text);
            },
            child: Text('ตกลง'),
          ),
        ],
      );
    },
  );
}

// ตัวอย่างการใช้งาน
ElevatedButton(
  onPressed: () async {
    final result = await showInputDialog(context);
    if (result != null && result.isNotEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('คุณกรอก: $result')),
      );
    }
  },
  child: Text('แสดง Dialog'),
)
```

### การแสดงหน้า Bottom Sheet

Bottom Sheet เป็นอีกทางเลือกหนึ่งในการแสดงข้อมูลหรือรับข้อมูลจากผู้ใช้:

```dart
// แสดง Modal Bottom Sheet
void showMyBottomSheet(BuildContext context) {
  showModalBottomSheet<void>(
    context: context,
    builder: (BuildContext context) {
      return Container(
        height: 200,
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: <Widget>[
            Text(
              'เลือกตัวเลือก',
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            SizedBox(height: 16),
            ListTile(
              leading: Icon(Icons.photo),
              title: Text('แกลเลอรี'),
              onTap: () {
                Navigator.pop(context);
                // ทำอะไรบางอย่าง...
              },
            ),
            ListTile(
              leading: Icon(Icons.camera_alt),
              title: Text('กล้อง'),
              onTap: () {
                Navigator.pop(context);
                // ทำอะไรบางอย่าง...
              },
            ),
          ],
        ),
      );
    },
  );
}

// แสดง Persistent Bottom Sheet
void showPersistentBottomSheet(BuildContext context) {
  Scaffold.of(context).showBottomSheet<void>(
    (BuildContext context) {
      return Container(
        height: 200,
        color: Colors.amber,
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: <Widget>[
              Text('นี่คือ Persistent Bottom Sheet'),
              ElevatedButton(
                child: Text('ปิด'),
                onPressed: () {
                  Navigator.pop(context);
                },
              ),
            ],
          ),
        ),
      );
    },
  );
}
```

### การใช้ Tab Navigation

Tab Navigation เป็นรูปแบบการนำทางที่พบบ่อยในแอปโมบาย:

```dart
class TabNavigationScreen extends StatefulWidget {
  @override
  _TabNavigationScreenState createState() => _TabNavigationScreenState();
}

class _TabNavigationScreenState extends State<TabNavigationScreen> with SingleTickerProviderStateMixin {
  late TabController _tabController;
  
  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 3, vsync: this);
  }
  
  @override
  void dispose() {
    _tabController.dispose();
    super.dispose();
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('แอปของฉัน'),
        bottom: TabBar(
          controller: _tabController,
          tabs: [
            Tab(icon: Icon(Icons.home), text: 'หน้าแรก'),
            Tab(icon: Icon(Icons.search), text: 'ค้นหา'),
            Tab(icon: Icon(Icons.settings), text: 'ตั้งค่า'),
          ],
        ),
      ),
      body: TabBarView(
        controller: _tabController,
        children: [
          HomeTab(),
          SearchTab(),
          SettingsTab(),
        ],
      ),
    );
  }
}

// ตัวอย่างของแต่ละแท็บ
class HomeTab extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Center(child: Text('เนื้อหาหน้าแรก'));
  }
}

class SearchTab extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Center(child: Text('เนื้อหาหน้าค้นหา'));
  }
}

class SettingsTab extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Center(child: Text('เนื้อหาหน้าตั้งค่า'));
  }
}
```

หรือใช้ `BottomNavigationBar` สำหรับแท็บด้านล่าง:

```dart
class BottomTabNavigationScreen extends StatefulWidget {
  @override
  _BottomTabNavigationScreenState createState() => _BottomTabNavigationScreenState();
}

class _BottomTabNavigationScreenState extends State<BottomTabNavigationScreen> {
  int _selectedIndex = 0;
  
  final List<Widget> _screens = [
    HomeTab(),
    SearchTab(),
    SettingsTab(),
  ];
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('แอปของฉัน'),
      ),
      body: _screens[_selectedIndex],
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _selectedIndex,
        onTap: (index) {
          setState(() {
            _selectedIndex = index;
          });
        },
        items: [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'หน้าแรก',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.search),
            label: 'ค้นหา',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.settings),
            label: 'ตั้งค่า',
          ),
        ],
      ),
    );
  }
}
```

### การใช้ Drawer Navigation

Drawer เป็นอีกรูปแบบการนำทางที่นิยมใช้ในแอป เหมาะสำหรับเมนูที่มีรายการมาก:

```dart
class DrawerNavigationScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('แอปของฉัน'),
      ),
      drawer: Drawer(
        child: ListView(
          padding: EdgeInsets.zero,
          children: <Widget>[
            DrawerHeader(
              decoration: BoxDecoration(
                color: Colors.blue,
              ),
              child: Text(
                'เมนู',
                style: TextStyle(
                  color: Colors.white,
                  fontSize: 24,
                ),
              ),
            ),
            ListTile(
              leading: Icon(Icons.home),
              title: Text('หน้าแรก'),
              onTap: () {
                // ปิด Drawer
                Navigator.pop(context);
                // นำทางไปยังหน้าแรก
                Navigator.pushNamed(context, '/');
              },
            ),
            ListTile(
              leading: Icon(Icons.account_circle),
              title: Text('โปรไฟล์'),
              onTap: () {
                Navigator.pop(context);
                Navigator.pushNamed(context, '/profile');
              },
            ),
            ListTile(
              leading: Icon(Icons.settings),
              title: Text('ตั้งค่า'),
              onTap: () {
                Navigator.pop(context);
                Navigator.pushNamed(context, '/settings');
              },
            ),
            Divider(),
            ListTile(
              leading: Icon(Icons.exit_to_app),
              title: Text('ออกจากระบบ'),
              onTap: () {
                Navigator.pop(context);
                // ทำการออกจากระบบ
                // ...
              },
            ),
          ],
        ),
      ),
      body: Center(
        child: Text('เนื้อหาหลัก'),
      ),
    );
  }
}
```

การใช้ Drawer ที่มีประสิทธิภาพควรคำนึงถึงปัจจัยต่อไปนี้:

1. **การระบุหน้าปัจจุบัน**: ควรแสดงให้ผู้ใช้เห็นว่ากำลังอยู่ที่หน้าไหน โดยไฮไลท์รายการที่เกี่ยวข้อง:

```dart
ListTile(
  leading: Icon(
    Icons.home,
    color: _currentPage == 'home' ? Colors.blue : null,
  ),
  title: Text(
    'หน้าแรก',
    style: TextStyle(
      color: _currentPage == 'home' ? Colors.blue : null,
      fontWeight: _currentPage == 'home' ? FontWeight.bold : FontWeight.normal,
    ),
  ),
  onTap: () {
    // ...
  },
)
```

2. **การแบ่งกลุ่มรายการ**: ใช้ `Divider` หรือหัวข้อย่อยเพื่อแบ่งกลุ่มรายการในเมนูที่มีหลายรายการ:

```dart
DrawerHeader(...),
// กลุ่มหน้าหลัก
ListTile(title: Text('หน้าหลัก'), onTap: () {}),
ListTile(title: Text('ข่าวสาร'), onTap: () {}),

Divider(),

// กลุ่มบัญชีผู้ใช้
Padding(
  padding: EdgeInsets.only(left: 16.0, top: 8.0),
  child: Text('บัญชีผู้ใช้', style: TextStyle(fontSize: 12, color: Colors.grey)),
),
ListTile(title: Text('โปรไฟล์'), onTap: () {}),
ListTile(title: Text('การตั้งค่า'), onTap: () {}),
```

3. **การปรับแต่งการสร้าง Drawer**: คุณสามารถแยกโค้ดของ Drawer ไปเป็นคลาสแยกต่างหากเพื่อให้โค้ดสะอาดขึ้น:

```dart
class AppDrawer extends StatelessWidget {
  final String currentPage;

  const AppDrawer({Key? key, required this.currentPage}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Drawer(
      child: ListView(
        // ...รายการเมนู...
      ),
    );
  }
}

// การใช้งาน
Scaffold(
  drawer: AppDrawer(currentPage: 'home'),
  // ...
)
```

## แนวทางปฏิบัติที่ดี

### การออกแบบโครงสร้างการนำทาง

1. **วางแผนเส้นทาง**: ออกแบบโครงสร้างการนำทางของแอปทั้งหมดก่อนเริ่มพัฒนา แนะนำให้วาดเป็นแผนภาพเพื่อให้เห็นภาพรวมของการเชื่อมโยงระหว่างหน้าต่างๆ

2. **แบ่งกลุ่มเส้นทาง**: จัดกลุ่มเส้นทางตามฟีเจอร์หรือส่วนของแอป เพื่อให้โค้ดเป็นระเบียบและง่ายต่อการบำรุงรักษา

```dart
// ตัวอย่างการจัดกลุ่มเส้นทางด้วย GoRouter
final router = GoRouter(
  routes: [
    // กลุ่มการยืนยันตัวตน
    GoRoute(
      path: '/login',
      builder: (context, state) => LoginScreen(),
    ),
    GoRoute(
      path: '/register',
      builder: (context, state) => RegisterScreen(),
    ),
    
    // กลุ่มหน้าหลัก
    GoRoute(
      path: '/',
      builder: (context, state) => HomeScreen(),
      routes: [
        // กลุ่มสินค้า
        GoRoute(
          path: 'products',
          builder: (context, state) => ProductListScreen(),
          routes: [
            GoRoute(
              path: ':id',
              builder: (context, state) {
                final id = state.params['id']!;
                return ProductDetailScreen(id: id);
              },
            ),
          ],
        ),
        // กลุ่มโปรไฟล์
        GoRoute(
          path: 'profile',
          builder: (context, state) => ProfileScreen(),
          routes: [
            GoRoute(
              path: 'edit',
              builder: (context, state) => EditProfileScreen(),
            ),
          ],
        ),
      ],
    ),
  ],
);
```

3. **กำหนดชื่อให้มีความหมาย**: ใช้ชื่อที่สื่อความหมายและคงเส้นคงวาสำหรับเส้นทาง เช่น:
   - `/products` แทน `/p`
   - `/products/:id` แทน `/products/detail`
   - `/settings/notifications` แทน `/s/n`

4. **การกำหนดชื่อเส้นทาง**: หากใช้ Named Routes หรือเส้นทางที่มีการตั้งชื่อ ควรใช้รูปแบบที่คงเส้นคงวา:

```dart
// GoRouter
GoRoute(
  path: 'products/:id',
  name: 'product-details', // ชื่อเส้นทาง
  builder: (context, state) => ProductDetailScreen(id: state.params['id']!),
),

// การใช้งาน
context.goNamed('product-details', params: {'id': '123'});
```

### การจัดการกับ Back Button

การจัดการกับปุ่ม Back เป็นสิ่งสำคัญเพื่อให้ผู้ใช้มีประสบการณ์ที่ดีในการนำทาง:

1. **การป้องกันการออกจากแอปโดยไม่ตั้งใจ**: ใช้ `WillPopScope` เพื่อตรวจจับการกดปุ่ม Back และแสดงการยืนยัน:

```dart
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return WillPopScope(
      onWillPop: () async {
        return await showDialog(
          context: context,
          builder: (context) => AlertDialog(
            title: Text('ยืนยันการออก'),
            content: Text('คุณต้องการออกจากแอปหรือไม่?'),
            actions: [
              TextButton(
                onPressed: () => Navigator.of(context).pop(false),
                child: Text('ไม่'),
              ),
              TextButton(
                onPressed: () => Navigator.of(context).pop(true),
                child: Text('ใช่'),
              ),
            ],
          ),
        ) ?? false;
      },
      child: Scaffold(
        appBar: AppBar(title: Text('หน้าแรก')),
        body: Center(child: Text('เนื้อหาหน้าแรก')),
      ),
    );
  }
}
```

2. **การใช้ PopScope แทน WillPopScope (Flutter 3.10+)**: ใน Flutter เวอร์ชันใหม่ แนะนำให้ใช้ `PopScope` ซึ่งเป็นวิดเจ็ตที่ปรับปรุงมาจาก `WillPopScope`:

```dart
PopScope(
  canPop: false, // ป้องกันการ pop โดยอัตโนมัติ
  onPopInvoked: (didPop) async {
    if (didPop) return;
    
    final result = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('ยืนยันการออก'),
        content: Text('คุณต้องการออกจากแอปหรือไม่?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(context).pop(false),
            child: Text('ไม่'),
          ),
          TextButton(
            onPressed: () => Navigator.of(context).pop(true),
            child: Text('ใช่'),
          ),
        ],
      ),
    );
    
    if (result ?? false) {
      Navigator.of(context).pop();
    }
  },
  child: Scaffold(
    // ...
  ),
)
```

3. **การจัดการกับการกด Back ในแท็บ**: สำหรับแอปที่ใช้การนำทางแท็บ ควรกำหนดพฤติกรรมเมื่อกดปุ่ม Back:

```dart
class TabsScreen extends StatefulWidget {
  @override
  _TabsScreenState createState() => _TabsScreenState();
}

class _TabsScreenState extends State<TabsScreen> {
  int _selectedTabIndex = 0;

  @override
  Widget build(BuildContext context) {
    return PopScope(
      onPopInvoked: (didPop) async {
        if (didPop) return;
        
        // ถ้าไม่ได้อยู่ที่แท็บแรก ให้กลับไปที่แท็บแรก
        if (_selectedTabIndex != 0) {
          setState(() {
            _selectedTabIndex = 0;
          });
        } 
        // ถ้าอยู่ที่แท็บแรกแล้ว ให้แสดงการยืนยันการออกจากแอป
        else {
          final result = await showExitConfirmationDialog(context);
          if (result ?? false) {
            Navigator.of(context).pop();
          }
        }
      },
      child: Scaffold(
        body: _buildScreenForIndex(_selectedTabIndex),
        bottomNavigationBar: BottomNavigationBar(
          currentIndex: _selectedTabIndex,
          onTap: (index) {
            setState(() {
              _selectedTabIndex = index;
            });
          },
          items: [
            BottomNavigationBarItem(icon: Icon(Icons.home), label: 'หน้าแรก'),
            BottomNavigationBarItem(icon: Icon(Icons.search), label: 'ค้นหา'),
            BottomNavigationBarItem(icon: Icon(Icons.person), label: 'โปรไฟล์'),
          ],
        ),
      ),
    );
  }
  
  Widget _buildScreenForIndex(int index) {
    switch (index) {
      case 0: return HomeTab();
      case 1: return SearchTab();
      case 2: return ProfileTab();
      default: return HomeTab();
    }
  }
  
  Future<bool?> showExitConfirmationDialog(BuildContext context) {
    return showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('ยืนยันการออก'),
        content: Text('คุณต้องการออกจากแอปหรือไม่?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(context).pop(false),
            child: Text('ไม่'),
          ),
          TextButton(
            onPressed: () => Navigator.of(context).pop(true),
            child: Text('ใช่'),
          ),
        ],
      ),
    );
  }
}
```

### การทำ Transition Animations

การเปลี่ยนหน้าด้วยแอนิเมชันที่สวยงามช่วยเพิ่มประสบการณ์ผู้ใช้ให้ดียิ่งขึ้น:

1. **การสร้าง Custom Route Transitions**:

```dart
class SlideRightRoute<T> extends PageRouteBuilder<T> {
  final Widget page;
  
  SlideRightRoute({required this.page})
      : super(
          pageBuilder: (context, animation, secondaryAnimation) => page,
          transitionsBuilder: (context, animation, secondaryAnimation, child) {
            const begin = Offset(-1.0, 0.0);
            const end = Offset.zero;
            const curve = Curves.easeInOut;
            
            var tween = Tween(begin: begin, end: end).chain(CurveTween(curve: curve));
            var offsetAnimation = animation.drive(tween);
            
            return SlideTransition(position: offsetAnimation, child: child);
          },
        );
}

// การใช้งาน
Navigator.push(
  context,
  SlideRightRoute(page: DetailScreen()),
);
```

2. **การใช้ Hero Animation**: Hero Animation ช่วยให้การเปลี่ยนหน้าดูราบรื่นยิ่งขึ้น โดยเฉพาะเมื่อมีองค์ประกอบที่ปรากฏในทั้งสองหน้า:

```dart
// ในหน้าแรก
GridView.builder(
  itemCount: products.length,
  itemBuilder: (context, index) {
    return GestureDetector(
      onTap: () {
        Navigator.push(
          context,
          MaterialPageRoute(
            builder: (context) => ProductDetailScreen(product: products[index]),
          ),
        );
      },
      child: Card(
        child: Column(
          children: [
            Hero(
              tag: 'product-${products[index].id}', // tag เดียวกับในหน้ารายละเอียด
              child: Image.network(products[index].imageUrl),
            ),
            Text(products[index].name),
          ],
        ),
      ),
    );
  },
)

// ในหน้ารายละเอียด
class ProductDetailScreen extends StatelessWidget {
  final Product product;
  
  ProductDetailScreen({required this.product});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(product.name)),
      body: Column(
        children: [
          Hero(
            tag: 'product-${product.id}', // tag เดียวกับในหน้ารายการ
            child: Image.network(product.imageUrl),
          ),
          // รายละเอียดอื่นๆ
        ],
      ),
    );
  }
}
```

3. **การกำหนดเวลาและลักษณะแอนิเมชัน**:

```dart
// กำหนด Duration และ Curve ของ Route
MaterialPageRoute(
  builder: (context) => DetailScreen(),
  settings: RouteSettings(name: '/details'),
  transitionDuration: Duration(milliseconds: 500),
)

// หรือกำหนดเองทั้งหมดด้วย PageRouteBuilder
PageRouteBuilder(
  pageBuilder: (context, animation, secondaryAnimation) => DetailScreen(),
  transitionDuration: Duration(milliseconds: 500),
  reverseTransitionDuration: Duration(milliseconds: 500),
  transitionsBuilder: (context, animation, secondaryAnimation, child) {
    // Fade transition
    var fadeAnimation = CurvedAnimation(
      parent: animation,
      curve: Curves.easeInOut,
    );
    
    return FadeTransition(
      opacity: fadeAnimation,
      child: child,
    );
  },
)
```

4. **การรวมหลายแอนิเมชันเข้าด้วยกัน**:

```dart
PageRouteBuilder(
  pageBuilder: (context, animation, secondaryAnimation) => DetailScreen(),
  transitionsBuilder: (context, animation, secondaryAnimation, child) {
    var curve = Curves.easeInOut;
    var curveTween = CurveTween(curve: curve);
    
    // Scale animation
    var scaleAnimation = Tween<double>(
      begin: 0.8,
      end: 1.0,
    ).animate(animation.drive(curveTween));
    
    // Fade animation
    var fadeAnimation = Tween<double>(
      begin: 0.0,
      end: 1.0,
    ).animate(animation.drive(curveTween));
    
    return FadeTransition(
      opacity: fadeAnimation,
      child: ScaleTransition(
        scale: scaleAnimation,
        child: child,
      ),
    );
  },
)
```

## การจัดการ State ระหว่างเส้นทาง

การจัดการ State ระหว่างการนำทางเป็นเรื่องสำคัญเพื่อให้แอปทำงานได้อย่างถูกต้องและมีประสิทธิภาพ:

1. **การใช้ State Management กับการนำทาง**: หากคุณใช้ Provider, Riverpod, Bloc หรือ GetX ควรวางแผนว่าจะจัดการข้อมูลอย่างไรระหว่างหน้าต่างๆ

```dart
// ตัวอย่างการใช้ Provider กับการนำทาง
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => CartProvider()),
        ChangeNotifierProvider(create: (_) => AuthProvider()),
      ],
      child: MyApp(),
    ),
  );
}

// การอ่านข้อมูลในหน้าปลายทาง
class ProductDetailScreen extends StatelessWidget {
  final String productId;
  
  ProductDetailScreen({required this.productId});
  
  @override
  Widget build(BuildContext context) {
    // อ่านข้อมูลจาก Provider
    final cart = Provider.of<CartProvider>(context);
    
    return Scaffold(
      appBar: AppBar(title: Text('รายละเอียดสินค้า')),
      body: Column(
        children: [
          // เนื้อหาหน้า
          // ...
          
          ElevatedButton(
            onPressed: () {
              // เรียกใช้เมธอดของ Provider
              cart.addItem(productId, 1);
              
              ScaffoldMessenger.of(context).showSnackBar(
                SnackBar(content: Text('เพิ่มสินค้าลงตะกร้าแล้ว')),
              );
            },
            child: Text('เพิ่มลงตะกร้า'),
          ),
        ],
      ),
    );
  }
}
```

2. **การส่ง Callback Functions**: อีกวิธีหนึ่งคือการส่ง Callback Functions เพื่ออัปเดตข้อมูลจากหน้าลูกกลับไปยังหน้าแม่:

```dart
class ProductListScreen extends StatefulWidget {
  @override
  _ProductListScreenState createState() => _ProductListScreenState();
}

class _ProductListScreenState extends State<ProductListScreen> {
  List<Product> _products = [];
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('รายการสินค้า')),
      body: ListView.builder(
        itemCount: _products.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(_products[index].name),
            trailing: IconButton(
              icon: Icon(Icons.edit),
              onPressed: () async {
                // ส่ง callback function ไปยังหน้าแก้ไข
                final updatedProduct = await Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (context) => EditProductScreen(
                      product: _products[index],
                      onUpdate: (updatedProduct) {
                        // callback function จะถูกเรียกเมื่อข้อมูลถูกอัปเดต
                        return updatedProduct;
                      },
                    ),
                  ),
                );
                
                if (updatedProduct != null) {
                  setState(() {
                    // อัปเดตรายการสินค้า
                    _products[index] = updatedProduct;
                  });
                }
              },
            ),
          );
        },
      ),
    );
  }
}

class EditProductScreen extends StatefulWidget {
  final Product product;
  final Function(Product) onUpdate;
  
  EditProductScreen({required this.product, required this.onUpdate});
  
  @override
  _EditProductScreenState createState() => _EditProductScreenState();
}

class _EditProductScreenState extends State<EditProductScreen> {
  late TextEditingController _nameController;
  
  @override
  void initState() {
    super.initState();
    _nameController = TextEditingController(text: widget.product.name);
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('แก้ไขสินค้า')),
      body: Padding(
        padding: EdgeInsets.all(16.0),
        child: Column(
          children: [
            TextField(
              controller: _nameController,
              decoration: InputDecoration(labelText: 'ชื่อสินค้า'),
            ),
            SizedBox(height: 16),
            ElevatedButton(
              onPressed: () {
                // สร้างผลิตภัณฑ์ที่อัปเดตแล้ว
                final updatedProduct = Product(
                  id: widget.product.id,
                  name: _nameController.text,
                  // อัปเดตข้อมูลอื่นๆ...
                );
                
                // เรียกใช้ callback function
                final result = widget.onUpdate(updatedProduct);
                
                // ส่งผลลัพธ์กลับไปยังหน้าที่เรียก
                Navigator.pop(context, result);
              },
              child: Text('บันทึก'),
            ),
          ],
        ),
      ),
    );
  }
  
  @override
  void dispose() {
    _nameController.dispose();
    super.dispose();
  }
}
```

## สรุป

การนำทางใน Flutter มีหลายวิธีและรูปแบบ แต่ละวิธีมีข้อดีและข้อเสียต่างกัน:

1. **Navigator 1.0 (Imperative API)**:
   - ข้อดี: ใช้งานง่าย เข้าใจง่าย เหมาะสำหรับแอปขนาดเล็กถึงขนาดกลาง
   - ข้อเสีย: จัดการ Deep Links และสถานะซับซ้อนได้ยาก

2. **Navigator 2.0 (Declarative API)**:
   - ข้อดี: จัดการ Deep Links และสถานะซับซ้อนได้ดี รองรับ Web URL
   - ข้อเสีย: มีความซับซ้อนสูง เส้นโค้งการเรียนรู้ชัน

3. **แพ็คเกจเสริม (GoRouter, Auto Route, GetX)**:
   - ข้อดี: ช่วยลดความซับซ้อนของ Navigator 2.0 มีฟีเจอร์เพิ่มเติม
   - ข้อเสีย: ต้องเรียนรู้และพึ่งพาไลบรารีภายนอก

การเลือกวิธีการนำทางควรพิจารณาจากความต้องการของแอปพลิเคชัน:
- สำหรับแอปขนาดเล็ก: Navigator 1.0 อาจเพียงพอ
- สำหรับแอปขนาดกลางถึงใหญ่: พิจารณาใช้แพ็คเกจเช่น GoRouter หรือ Auto Route
- หากต้องการระบบจัดการสถานะและการนำทางในตัวเดียวกัน: GetX อาจเป็นตัวเลือกที่ดี

ไม่ว่าจะเลือกใช้วิธีใด การวางแผนโครงสร้างการนำทางที่ดีตั้งแต่เริ่มต้นจะช่วยให้การพัฒนาแอปเป็นไปอย่างราบรื่นและง่ายต่อการบำรุงรักษาในระยะยาว
