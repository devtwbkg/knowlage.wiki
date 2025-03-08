# Networking ใน Flutter 

## สารบัญ

- [บทนำ](#บทนำ)
- [การใช้ HTTP Package](#การใช้-http-package)
  - [การติดตั้ง HTTP Package](#การติดตั้ง-http-package)
  - [การทำ GET Request](#การทำ-get-request)
  - [การทำ POST Request](#การทำ-post-request)
- [การแปลงข้อมูล JSON](#การแปลงข้อมูล-json)
  - [การแปลง JSON เป็น Dart Object](#การแปลง-json-เป็น-dart-object)
  - [การแปลง Dart Object เป็น JSON](#การแปลง-dart-object-เป็น-json)
- [การแสดงผลข้อมูลจาก Network](#การแสดงผลข้อมูลจาก-network)
  - [การใช้ FutureBuilder](#การใช้-futurebuilder)
  - [การจัดการสถานะการโหลด](#การจัดการสถานะการโหลด)
  - [การจัดการข้อผิดพลาด](#การจัดการข้อผิดพลาด)
- [การดาวน์โหลดไฟล์และรูปภาพ](#การดาวน์โหลดไฟล์และรูปภาพ)
  - [การโหลดรูปภาพด้วย Image.network](#การโหลดรูปภาพด้วย-imagenetwork)
  - [การใช้ CachedNetworkImage](#การใช้-cachednetworkimage)
- [การสร้าง RESTful API Client](#การสร้าง-restful-api-client)
  - [การสร้าง API Service](#การสร้าง-api-service)
  - [การจัดการ Headers และ Authentication](#การจัดการ-headers-และ-authentication)
- [การจัดการข้อมูลแบบเรียลไทม์](#การจัดการข้อมูลแบบเรียลไทม์)
  - [การใช้ WebSockets](#การใช้-websockets)
- [แนวทางปฏิบัติที่ดี](#แนวทางปฏิบัติที่ดี)
  - [การแยก Data Layer](#การแยก-data-layer)
  - [การจัดการ Loading และ Error States](#การจัดการ-loading-และ-error-states)
  - [การทำ Caching](#การทำ-caching)
  - [การทดสอบ Network Calls](#การทดสอบ-network-calls)
- [ตัวอย่างโปรเจ็กต์](#ตัวอย่างโปรเจ็กต์)
- [สรุป](#สรุป)

## บทนำ

การติดต่อกับเซิร์ฟเวอร์หรือ API ภายนอกเป็นส่วนสำคัญของแอปพลิเคชันสมัยใหม่ แอปพลิเคชันส่วนใหญ่จำเป็นต้องเชื่อมต่อกับอินเทอร์เน็ตเพื่อดึงข้อมูล อัปโหลดข้อมูล หรือประมวลผลข้อมูลบนเซิร์ฟเวอร์

Flutter มีเครื่องมือและไลบรารีหลายตัวที่ช่วยให้การทำ Networking เป็นเรื่องง่าย ไม่ว่าจะเป็นการเรียกใช้ API, การดาวน์โหลดไฟล์ หรือการเชื่อมต่อแบบเรียลไทม์ผ่าน WebSockets

ในเอกสารนี้ เราจะอธิบายวิธีการทำ Networking ใน Flutter ตั้งแต่พื้นฐานไปจนถึงเทคนิคขั้นสูง พร้อมยกตัวอย่างโค้ดประกอบเพื่อให้เข้าใจได้ง่ายขึ้น

## การใช้ HTTP Package

### การติดตั้ง HTTP Package

ก่อนที่จะเริ่มต้นทำ HTTP Request ใน Flutter เราจำเป็นต้องติดตั้ง HTTP Package ก่อน โดยเพิ่มในไฟล์ `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.1.0  # เวอร์ชันล่าสุด ณ ปัจจุบัน
```

จากนั้นรันคำสั่ง `flutter pub get` เพื่อติดตั้งแพ็คเกจ

เมื่อติดตั้งเสร็จแล้ว เราสามารถนำเข้า HTTP Package ในโค้ดได้ดังนี้:

```dart
import 'package:http/http.dart' as http;
```

### การทำ GET Request

GET Request เป็นวิธีการที่ใช้บ่อยที่สุดในการดึงข้อมูลจาก API ต่อไปนี้เป็นตัวอย่างการทำ GET Request ใน Flutter:

```dart
Future<void> fetchData() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  
  try {
    final response = await http.get(url);
    
    if (response.statusCode == 200) {
      // การร้องขอสำเร็จ
      print('ได้รับข้อมูลแล้ว: ${response.body}');
    } else {
      // การร้องขอล้มเหลว
      print('เกิดข้อผิดพลาด: ${response.statusCode}');
    }
  } catch (e) {
    // เกิดข้อผิดพลาดในการเชื่อมต่อ
    print('เกิดข้อผิดพลาดในการเชื่อมต่อ: $e');
  }
}
```

สิ่งสำคัญที่ควรสังเกต:
1. เราใช้ `Uri.parse()` เพื่อแปลง URL String เป็นออบเจ็กต์ `Uri`
2. ใช้ `async` และ `await` เพื่อรอให้การร้องขอเสร็จสิ้น
3. ตรวจสอบ `statusCode` เพื่อตรวจสอบว่าการร้องขอสำเร็จหรือไม่
4. ใช้ `try-catch` เพื่อจัดการข้อผิดพลาดในการเชื่อมต่อ

### การทำ POST Request

POST Request ใช้สำหรับการส่งข้อมูลไปยังเซิร์ฟเวอร์ เช่น การส่งแบบฟอร์ม การสร้างข้อมูลใหม่ หรือการอัปโหลดไฟล์ ต่อไปนี้เป็นตัวอย่างการทำ POST Request:

```dart
Future<void> createPost() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  
  // ข้อมูลที่ต้องการส่ง
  final data = {
    'title': 'หัวข้อใหม่',
    'body': 'เนื้อหาโพสต์ใหม่',
    'userId': 1,
  };
  
  try {
    final response = await http.post(
      url,
      headers: {
        'Content-Type': 'application/json; charset=UTF-8',
      },
      body: jsonEncode(data),
    );
    
    if (response.statusCode == 201) {
      // การสร้างสำเร็จ
      print('สร้างข้อมูลสำเร็จ: ${response.body}');
    } else {
      // การสร้างล้มเหลว
      print('เกิดข้อผิดพลาด: ${response.statusCode}');
    }
  } catch (e) {
    // เกิดข้อผิดพลาดในการเชื่อมต่อ
    print('เกิดข้อผิดพลาดในการเชื่อมต่อ: $e');
  }
}
```

สิ่งสำคัญที่ควรสังเกต:
1. เราระบุ Headers เพื่อบอกเซิร์ฟเวอร์ว่าเรากำลังส่งข้อมูลในรูปแบบ JSON
2. ใช้ `jsonEncode()` จาก package `dart:convert` เพื่อแปลง Map เป็น JSON string
3. ตรวจสอบ `statusCode` (201 หมายถึงการสร้างสำเร็จ)

## การแปลงข้อมูล JSON

ในการทำงานกับ API ส่วนใหญ่ เราจะได้รับและส่งข้อมูลในรูปแบบ JSON ใน Dart เราสามารถแปลง JSON เป็น Dart Object และแปลง Dart Object เป็น JSON ได้

### การแปลง JSON เป็น Dart Object

ต่อไปนี้เป็นตัวอย่างการแปลง JSON เป็น Dart Object:

```dart
import 'dart:convert';

// สร้างคลาสสำหรับโพสต์
class Post {
  final int id;
  final String title;
  final String body;
  final int userId;
  
  Post({
    required this.id,
    required this.title,
    required this.body,
    required this.userId,
  });
  
  // Factory constructor สำหรับแปลง JSON เป็น Post object
  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      id: json['id'],
      title: json['title'],
      body: json['body'],
      userId: json['userId'],
    );
  }
}

// ฟังก์ชันสำหรับดึงข้อมูลโพสต์
Future<List<Post>> fetchPosts() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  
  final response = await http.get(url);
  
  if (response.statusCode == 200) {
    // แปลง JSON string เป็น List ของ Map
    final List<dynamic> jsonList = jsonDecode(response.body);
    
    // แปลงแต่ละ Map เป็น Post object
    return jsonList.map((json) => Post.fromJson(json)).toList();
  } else {
    throw Exception('ไม่สามารถโหลดข้อมูลโพสต์');
  }
}
```

### การแปลง Dart Object เป็น JSON

ส่วนการแปลง Dart Object เป็น JSON สามารถทำได้ดังนี้:

```dart
class Post {
  final int id;
  final String title;
  final String body;
  final int userId;
  
  Post({
    required this.id,
    required this.title,
    required this.body,
    required this.userId,
  });
  
  // Factory constructor สำหรับแปลง JSON เป็น Post object
  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      id: json['id'],
      title: json['title'],
      body: json['body'],
      userId: json['userId'],
    );
  }
  
  // เมธอดสำหรับแปลง Post object เป็น Map (เพื่อแปลงเป็น JSON)
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'title': title,
      'body': body,
      'userId': userId,
    };
  }
}

// การใช้งาน
void createPost(Post post) async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  
  final response = await http.post(
    url,
    headers: {'Content-Type': 'application/json; charset=UTF-8'},
    body: jsonEncode(post.toJson()),
  );
  
  // จัดการผลลัพธ์...
}
```

## การแสดงผลข้อมูลจาก Network

เมื่อเราดึงข้อมูลจากเครือข่ายแล้ว เราต้องแสดงผลข้อมูลนั้นบนหน้าจอ โดยทั่วไปเราจะใช้ FutureBuilder เพื่อจัดการกับข้อมูลที่ยังไม่มาถึง

### การใช้ FutureBuilder

FutureBuilder เป็น Widget ที่ช่วยให้เราแสดงผลข้อมูลที่มาจาก Future (เช่น การเรียก API) ได้อย่างง่ายดาย:

```dart
class PostsScreen extends StatefulWidget {
  @override
  _PostsScreenState createState() => _PostsScreenState();
}

class _PostsScreenState extends State<PostsScreen> {
  late Future<List<Post>> futurePosts;
  
  @override
  void initState() {
    super.initState();
    futurePosts = fetchPosts();
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('โพสต์ทั้งหมด'),
      ),
      body: FutureBuilder<List<Post>>(
        future: futurePosts,
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return Center(child: CircularProgressIndicator());
          } else if (snapshot.hasError) {
            return Center(child: Text('เกิดข้อผิดพลาด: ${snapshot.error}'));
          } else if (snapshot.hasData) {
            final posts = snapshot.data!;
            
            return ListView.builder(
              itemCount: posts.length,
              itemBuilder: (context, index) {
                final post = posts[index];
                
                return ListTile(
                  title: Text(post.title),
                  subtitle: Text(post.body),
                );
              },
            );
          } else {
            return Center(child: Text('ไม่พบข้อมูล'));
          }
        },
      ),
    );
  }
}
```

### การจัดการสถานะการโหลด

ในตัวอย่างข้างต้น เราได้จัดการสถานะต่างๆ ดังนี้:
1. **กำลังโหลด**: แสดง CircularProgressIndicator
2. **มีข้อผิดพลาด**: แสดงข้อความแจ้งเตือนข้อผิดพลาด
3. **มีข้อมูล**: แสดงรายการข้อมูล
4. **ไม่มีข้อมูล**: แสดงข้อความว่าไม่พบข้อมูล

### การจัดการข้อผิดพลาด

การจัดการข้อผิดพลาดเป็นสิ่งสำคัญในการทำ Network Request เพราะอาจเกิดปัญหาได้หลายอย่าง เช่น:
- ไม่มีการเชื่อมต่ออินเทอร์เน็ต
- เซิร์ฟเวอร์ไม่ตอบสนอง
- ข้อมูลไม่ถูกต้องหรือไม่สมบูรณ์

ด้านล่างนี้เป็นตัวอย่างการจัดการข้อผิดพลาดที่ดีขึ้น:

```dart
Future<List<Post>> fetchPosts() async {
  try {
    final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
    final response = await http.get(url);
    
    if (response.statusCode == 200) {
      final List<dynamic> jsonList = jsonDecode(response.body);
      return jsonList.map((json) => Post.fromJson(json)).toList();
    } else if (response.statusCode == 404) {
      throw Exception('ไม่พบข้อมูล');
    } else {
      throw Exception('เซิร์ฟเวอร์เกิดข้อผิดพลาด: ${response.statusCode}');
    }
  } on SocketException {
    throw Exception('ไม่สามารถเชื่อมต่อกับเซิร์ฟเวอร์ได้ โปรดตรวจสอบการเชื่อมต่ออินเทอร์เน็ต');
  } on FormatException {
    throw Exception('ข้อมูลไม่ถูกต้อง');
  } catch (e) {
    throw Exception('เกิดข้อผิดพลาดที่ไม่คาดคิด: $e');
  }
}
```

## การดาวน์โหลดไฟล์และรูปภาพ

### การโหลดรูปภาพด้วย Image.network

Flutter มี Widget ที่ชื่อว่า `Image.network` ซึ่งช่วยให้เราสามารถโหลดและแสดงรูปภาพจาก URL ได้อย่างง่ายดาย:

```dart
Image.network(
  'https://picsum.photos/250?image=9',
  width: 200,
  height: 200,
  fit: BoxFit.cover,
  loadingBuilder: (context, child, loadingProgress) {
    if (loadingProgress == null) {
      return child;
    }
    return Center(
      child: CircularProgressIndicator(
        value: loadingProgress.expectedTotalBytes != null
            ? loadingProgress.cumulativeBytesLoaded / loadingProgress.expectedTotalBytes!
            : null,
      ),
    );
  },
  errorBuilder: (context, error, stackTrace) {
    return Container(
      width: 200,
      height: 200,
      color: Colors.grey[300],
      child: Icon(Icons.error, color: Colors.red),
    );
  },
)
```

### การใช้ CachedNetworkImage

การใช้ `CachedNetworkImage` จะช่วยให้เราสามารถแคชรูปภาพไว้ในเครื่องได้ ซึ่งจะช่วยลดการใช้งานอินเทอร์เน็ตและเพิ่มประสิทธิภาพของแอป:

```yaml
dependencies:
  cached_network_image: ^3.2.3
```

```dart
import 'package:cached_network_image/cached_network_image.dart';

CachedNetworkImage(
  imageUrl: 'https://picsum.photos/250?image=9',
  width: 200,
  height: 200,
  fit: BoxFit.cover,
  placeholder: (context, url) => Center(child: CircularProgressIndicator()),
  errorWidget: (context, url, error) => Icon(Icons.error),
)
```

## การสร้าง RESTful API Client

ในแอปพลิเคชันที่ใหญ่ขึ้น เราควรสร้าง API Client เพื่อจัดการการเรียก API ทั้งหมด ซึ่งจะช่วยให้โค้ดเป็นระเบียบและใช้ซ้ำได้ง่ายขึ้น

### การสร้าง API Service

```dart
class ApiService {
  final String baseUrl;
  final http.Client client;
  
  ApiService({
    required this.baseUrl,
    http.Client? client,
  }) : this.client = client ?? http.Client();
  
  Future<List<Post>> getPosts() async {
    final url = Uri.parse('$baseUrl/posts');
    final response = await client.get(url);
    
    if (response.statusCode == 200) {
      final List<dynamic> jsonList = jsonDecode(response.body);
      return jsonList.map((json) => Post.fromJson(json)).toList();
    } else {
      throw Exception('ไม่สามารถโหลดข้อมูลโพสต์ได้');
    }
  }
  
  Future<Post> getPost(int id) async {
    final url = Uri.parse('$baseUrl/posts/$id');
    final response = await client.get(url);
    
    if (response.statusCode == 200) {
      return Post.fromJson(jsonDecode(response.body));
    } else {
      throw Exception('ไม่พบโพสต์ที่มี ID: $id');
    }
  }
  
  Future<Post> createPost(Post post) async {
    final url = Uri.parse('$baseUrl/posts');
    final response = await client.post(
      url,
      headers: {'Content-Type': 'application/json; charset=UTF-8'},
      body: jsonEncode(post.toJson()),
    );
    
    if (response.statusCode == 201) {
      return Post.fromJson(jsonDecode(response.body));
    } else {
      throw Exception('ไม่สามารถสร้างโพสต์ได้');
    }
  }
  
  Future<Post> updatePost(Post post) async {
    final url = Uri.parse('$baseUrl/posts/${post.id}');
    final response = await client.put(
      url,
      headers: {'Content-Type': 'application/json; charset=UTF-8'},
      body: jsonEncode(post.toJson()),
    );
    
    if (response.statusCode == 200) {
      return Post.fromJson(jsonDecode(response.body));
    } else {
      throw Exception('ไม่สามารถอัปเดตโพสต์ได้');
    }
  }
  
  Future<void> deletePost(int id) async {
    final url = Uri.parse('$baseUrl/posts/$id');
    final response = await client.delete(url);
    
    if (response.statusCode != 200 && response.statusCode != 204) {
      throw Exception('ไม่สามารถลบโพสต์ได้');
    }
  }
  
  void dispose() {
    client.close();
  }
}
```

### การจัดการ Headers และ Authentication

ในการเรียกใช้ API ที่ต้องการการยืนยันตัวตน เราต้องเพิ่ม Headers ที่มีข้อมูลการยืนยันตัวตน เช่น Token:

```dart
class AuthenticatedApiService {
  final String baseUrl;
  final String token;
  final http.Client client;
  
  AuthenticatedApiService({
    required this.baseUrl,
    required this.token,
    http.Client? client,
  }) : this.client = client ?? http.Client();
  
  Map<String, String> get _headers => {
    'Content-Type': 'application/json; charset=UTF-8',
    'Authorization': 'Bearer $token',
  };
  
  Future<List<Post>> getPosts() async {
    final url = Uri.parse('$baseUrl/posts');
    final response = await client.get(
      url,
      headers: _headers,
    );
    
    if (response.statusCode == 200) {
      final List<dynamic> jsonList = jsonDecode(response.body);
      return jsonList.map((json) => Post.fromJson(json)).toList();
    } else if (response.statusCode == 401) {
      throw Exception('ไม่ได้รับอนุญาต โปรดเข้าสู่ระบบอีกครั้ง');
    } else {
      throw Exception('ไม่สามารถโหลดข้อมูลโพสต์ได้');
    }
  }
  
  // เมธอดอื่นๆ...
}
```

## การจัดการข้อมูลแบบเรียลไทม์

ในบางกรณี เราอาจต้องการรับข้อมูลแบบเรียลไทม์จากเซิร์ฟเวอร์ เช่น แอปแชท, การแจ้งเตือน, หรือข้อมูลตลาดหุ้น เราสามารถใช้ WebSockets เพื่อทำสิ่งนี้

### การใช้ WebSockets

เราสามารถใช้แพ็คเกจ `web_socket_channel` เพื่อทำงานกับ WebSockets:

```yaml
dependencies:
  web_socket_channel: ^2.4.0
```

```dart
import 'package:web_socket_channel/web_socket_channel.dart';
import 'package:web_socket_channel/status.dart' as status;

class WebSocketScreen extends StatefulWidget {
  @override
  _WebSocketScreenState createState() => _WebSocketScreenState();
}

class _WebSocketScreenState extends State<WebSocketScreen> {
  final TextEditingController _controller = TextEditingController();
  late WebSocketChannel _channel;
  List<String> _messages = [];
  
  @override
  void initState() {
    super.initState();
    _connectToWebSocket();
  }
  
  void _connectToWebSocket() {
    _channel = WebSocketChannel.connect(
      Uri.parse('wss://echo.websocket.events'),
    );
    
    _channel.stream.listen((message) {
      setState(() {
        _messages.add('ได้รับ: $message');
      });
    }, onError: (error) {
      print('เกิดข้อผิดพลาด: $error');
    }, onDone: () {
      print('การเชื่อมต่อ WebSocket ถูกปิด');
    });
  }
  
  void _sendMessage() {
    if (_controller.text.isNotEmpty) {
      _channel.sink.add(_controller.text);
      setState(() {
        _messages.add('ส่ง: ${_controller.text}');
      });
      _controller.clear();
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('WebSocket Demo'),
      ),
      body: Column(
        children: [
          Expanded(
            child: ListView.builder(
              itemCount: _messages.length,
              itemBuilder: (context, index) {
                return ListTile(
                  title: Text(_messages[index]),
                );
              },
            ),
          ),
          Padding(
            padding: EdgeInsets.all(8.0),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _controller,
                    decoration: InputDecoration(
                      labelText: 'ส่งข้อความ',
                      border: OutlineInputBorder(),
                    ),
                  ),
                ),
                SizedBox(width: 8),
                ElevatedButton(
                  onPressed: _sendMessage,
                  child: Text('ส่ง'),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
  
  @override
  void dispose() {
    _channel.sink.close(status.goingAway);
    _controller.dispose();
    super.dispose();
  }
}
```

## แนวทางปฏิบัติที่ดี

## การแยก Data Layer

เมื่อแอปพลิเคชันของเราใหญ่ขึ้น เราควรแยก Data Layer ออกจาก UI Layer โดยใช้หลักการ Repository Pattern ซึ่งเป็นรูปแบบการออกแบบที่แยกชั้นการเข้าถึงข้อมูล (Data Access Layer) ออกจากส่วนอื่นๆ ของแอปพลิเคชัน

### Repository Pattern

Repository Pattern เป็นรูปแบบการออกแบบที่ช่วยให้เราสามารถแยกโค้ดที่เกี่ยวข้องกับการจัดการข้อมูลออกจากโค้ดส่วนอื่นๆ ทำให้โค้ดเป็นระเบียบ มีความยืดหยุ่น และทดสอบได้ง่ายขึ้น

```dart
// 1. สร้าง Repository Interface
abstract class PostRepository {
  Future<List<Post>> getPosts();
  Future<Post> getPost(int id);
  Future<Post> createPost(Post post);
  Future<Post> updatePost(Post post);
  Future<void> deletePost(int id);
}

// 2. สร้าง Repository Implementation
class ApiPostRepository implements PostRepository {
  final ApiService apiService;
  
  ApiPostRepository({required this.apiService});
  
  @override
  Future<List<Post>> getPosts() async {
    return await apiService.getPosts();
  }
  
  @override
  Future<Post> getPost(int id) async {
    return await apiService.getPost(id);
  }
  
  @override
  Future<Post> createPost(Post post) async {
    return await apiService.createPost(post);
  }
  
  @override
  Future<Post> updatePost(Post post) async {
    return await apiService.updatePost(post);
  }
  
  @override
  Future<void> deletePost(int id) async {
    await apiService.deletePost(id);
  }
}
```

### การสร้างระบบแคช (Caching)

Repository Pattern ยังช่วยให้เราสามารถเพิ่มระบบแคชเพื่อลดการเรียก API ที่ไม่จำเป็น:

```dart
class CachedPostRepository implements PostRepository {
  final PostRepository remoteRepository;
  final Map<int, Post> _cache = {};
  List<Post>? _allPosts;
  
  CachedPostRepository({required this.remoteRepository});
  
  @override
  Future<List<Post>> getPosts() async {
    if (_allPosts == null) {
      _allPosts = await remoteRepository.getPosts();
      
      // เก็บแต่ละโพสต์ลงในแคช
      for (var post in _allPosts!) {
        _cache[post.id] = post;
      }
    }
    
    return _allPosts!;
  }
  
  @override
  Future<Post> getPost(int id) async {
    // ตรวจสอบว่ามีในแคชหรือไม่
    if (_cache.containsKey(id)) {
      return _cache[id]!;
    }
    
    // ถ้าไม่มีในแคช ดึงจาก API
    final post = await remoteRepository.getPost(id);
    _cache[id] = post;
    return post;
  }
  
  @override
  Future<Post> createPost(Post post) async {
    final newPost = await remoteRepository.createPost(post);
    
    // อัปเดตแคช
    _cache[newPost.id] = newPost;
    _allPosts?.add(newPost);
    
    return newPost;
  }
  
  @override
  Future<Post> updatePost(Post post) async {
    final updatedPost = await remoteRepository.updatePost(post);
    
    // อัปเดตแคช
    _cache[updatedPost.id] = updatedPost;
    
    // อัปเดตในรายการทั้งหมด
    if (_allPosts != null) {
      final index = _allPosts!.indexWhere((p) => p.id == updatedPost.id);
      if (index >= 0) {
        _allPosts![index] = updatedPost;
      }
    }
    
    return updatedPost;
  }
  
  @override
  Future<void> deletePost(int id) async {
    await remoteRepository.deletePost(id);
    
    // ลบออกจากแคช
    _cache.remove(id);
    
    // ลบออกจากรายการทั้งหมด
    _allPosts?.removeWhere((post) => post.id == id);
  }
  
  // เคลียร์แคช
  void clearCache() {
    _cache.clear();
    _allPosts = null;
  }
  
  // รีเฟรชข้อมูลทั้งหมด
  Future<List<Post>> refreshPosts() async {
    _allPosts = null;
    _cache.clear();
    return getPosts();
  }
}
```

### การใช้งาน Dependency Injection

การใช้ Dependency Injection ช่วยให้เราสามารถสร้าง Repository และส่งมันไปยังส่วนต่างๆ ของแอปได้อย่างง่ายดาย:

```dart
void main() {
  // สร้าง dependencies
  final apiService = ApiService(baseUrl: 'https://jsonplaceholder.typicode.com');
  final postRepository = CachedPostRepository(
    remoteRepository: ApiPostRepository(apiService: apiService),
  );
  
  runApp(MyApp(repository: postRepository));
}

class MyApp extends StatelessWidget {
  final PostRepository repository;
  
  const MyApp({Key? key, required this.repository}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: PostsScreen(repository: repository),
    );
  }
}

class PostsScreen extends StatefulWidget {
  final PostRepository repository;
  
  const PostsScreen({Key? key, required this.repository}) : super(key: key);
  
  @override
  _PostsScreenState createState() => _PostsScreenState();
}

class _PostsScreenState extends State<PostsScreen> {
  late Future<List<Post>> futurePosts;
  
  @override
  void initState() {
    super.initState();
    futurePosts = widget.repository.getPosts();
  }
  
  @override
  Widget build(BuildContext context) {
    // ...
  }
}
```

## การจัดการ Loading และ Error States

การจัดการสถานะการโหลดและข้อผิดพลาดเป็นส่วนสำคัญของการทำ Networking ในแอปพลิเคชัน การใช้ State Management เข้ามาช่วยจะทำให้การจัดการเหล่านี้ง่ายขึ้น

### การใช้ Provider สำหรับการจัดการสถานะ

```dart
// สร้าง Model สำหรับข้อมูลโพสต์
class PostsModel extends ChangeNotifier {
  final PostRepository repository;
  
  PostsModel({required this.repository});
  
  List<Post>? _posts;
  bool _isLoading = false;
  String? _error;
  
  List<Post>? get posts => _posts;
  bool get isLoading => _isLoading;
  String? get error => _error;
  
  Future<void> loadPosts() async {
    _isLoading = true;
    _error = null;
    notifyListeners();
    
    try {
      _posts = await repository.getPosts();
      _isLoading = false;
      notifyListeners();
    } catch (e) {
      _error = e.toString();
      _isLoading = false;
      notifyListeners();
    }
  }
  
  Future<void> refreshPosts() async {
    return loadPosts();
  }
  
  Future<void> deletePost(int id) async {
    try {
      await repository.deletePost(id);
      _posts?.removeWhere((post) => post.id == id);
      notifyListeners();
    } catch (e) {
      _error = e.toString();
      notifyListeners();
    }
  }
  
  Future<void> addPost(Post post) async {
    try {
      final newPost = await repository.createPost(post);
      _posts?.add(newPost);
      notifyListeners();
    } catch (e) {
      _error = e.toString();
      notifyListeners();
    }
  }
}

// การใช้งานใน Widget
class PostsScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (context) => PostsModel(
        repository: context.read<PostRepository>(),
      )..loadPosts(),
      child: Scaffold(
        appBar: AppBar(
          title: Text('โพสต์ทั้งหมด'),
          actions: [
            IconButton(
              icon: Icon(Icons.refresh),
              onPressed: () {
                context.read<PostsModel>().refreshPosts();
              },
            ),
          ],
        ),
        body: Consumer<PostsModel>(
          builder: (context, model, child) {
            if (model.isLoading) {
              return Center(child: CircularProgressIndicator());
            }
            
            if (model.error != null) {
              return Center(
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Text('เกิดข้อผิดพลาด: ${model.error}'),
                    SizedBox(height: 16),
                    ElevatedButton(
                      onPressed: () {
                        model.loadPosts();
                      },
                      child: Text('ลองอีกครั้ง'),
                    ),
                  ],
                ),
              );
            }
            
            if (model.posts == null || model.posts!.isEmpty) {
              return Center(child: Text('ไม่พบข้อมูล'));
            }
            
            return ListView.builder(
              itemCount: model.posts!.length,
              itemBuilder: (context, index) {
                final post = model.posts![index];
                return ListTile(
                  title: Text(post.title),
                  subtitle: Text(post.body),
                  trailing: IconButton(
                    icon: Icon(Icons.delete),
                    onPressed: () {
                      model.deletePost(post.id);
                    },
                  ),
                );
              },
            );
          },
        ),
        floatingActionButton: FloatingActionButton(
          onPressed: () {
            // เปิดหน้าจอเพิ่มโพสต์
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => AddPostScreen(),
              ),
            );
          },
          child: Icon(Icons.add),
        ),
      ),
    );
  }
}
```

## การทำ Caching

การทำแคชช่วยลดการใช้งานเครือข่ายและเพิ่มประสิทธิภาพของแอป นอกจากการทำแคชใน Repository แล้ว เรายังสามารถใช้แพ็คเกจเพิ่มเติมเพื่อเพิ่มความสามารถในการทำแคช

### การใช้ Shared Preferences สำหรับแคชข้อมูลขนาดเล็ก

```dart
import 'package:shared_preferences/shared_preferences.dart';

class SharedPreferencesPostRepository implements PostRepository {
  final PostRepository remoteRepository;
  static const String POSTS_KEY = 'posts_cache';
  
  SharedPreferencesPostRepository({required this.remoteRepository});
  
  @override
  Future<List<Post>> getPosts() async {
    // พยายามดึงจากแคชก่อน
    final prefs = await SharedPreferences.getInstance();
    final postsJson = prefs.getString(POSTS_KEY);
    
    if (postsJson != null) {
      try {
        final List<dynamic> jsonList = jsonDecode(postsJson);
        final posts = jsonList.map((json) => Post.fromJson(json)).toList();
        return posts;
      } catch (e) {
        print('เกิดข้อผิดพลาดในการแปลงข้อมูลแคช: $e');
      }
    }
    
    // ถ้าไม่มีในแคชหรือเกิดข้อผิดพลาด ดึงจาก API
    final posts = await remoteRepository.getPosts();
    
    // บันทึกลงในแคช
    try {
      final jsonList = posts.map((post) => post.toJson()).toList();
      await prefs.setString(POSTS_KEY, jsonEncode(jsonList));
    } catch (e) {
      print('เกิดข้อผิดพลาดในการบันทึกแคช: $e');
    }
    
    return posts;
  }
  
  // เมธอดอื่นๆ...
  
  Future<void> clearCache() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.remove(POSTS_KEY);
  }
}
```

### การใช้ SQLite สำหรับแคชข้อมูลขนาดใหญ่

สำหรับข้อมูลขนาดใหญ่ เราสามารถใช้ SQLite เพื่อเก็บข้อมูลลงในฐานข้อมูลในเครื่อง:

```dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';

class DatabaseHelper {
  static final DatabaseHelper instance = DatabaseHelper._();
  static Database? _database;
  
  DatabaseHelper._();
  
  Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await _initDatabase();
    return _database!;
  }
  
  Future<Database> _initDatabase() async {
    final databasesPath = await getDatabasesPath();
    final path = join(databasesPath, 'posts.db');
    
    return await openDatabase(
      path,
      version: 1,
      onCreate: (db, version) async {
        await db.execute('''
          CREATE TABLE posts(
            id INTEGER PRIMARY KEY,
            title TEXT,
            body TEXT,
            userId INTEGER
          )
        ''');
      },
    );
  }
  
  Future<void> insertPost(Post post) async {
    final db = await database;
    await db.insert(
      'posts',
      post.toJson(),
      conflictAlgorithm: ConflictAlgorithm.replace,
    );
  }
  
  Future<void> insertPosts(List<Post> posts) async {
    final db = await database;
    final batch = db.batch();
    
    for (var post in posts) {
      batch.insert(
        'posts',
        post.toJson(),
        conflictAlgorithm: ConflictAlgorithm.replace,
      );
    }
    
    await batch.commit();
  }
  
  Future<List<Post>> getPosts() async {
    final db = await database;
    final List<Map<String, dynamic>> maps = await db.query('posts');
    
    return List.generate(maps.length, (i) {
      return Post.fromJson(maps[i]);
    });
  }
  
  Future<Post?> getPost(int id) async {
    final db = await database;
    final List<Map<String, dynamic>> maps = await db.query(
      'posts',
      where: 'id = ?',
      whereArgs: [id],
    );
    
    if (maps.isNotEmpty) {
      return Post.fromJson(maps.first);
    }
    
    return null;
  }
  
  Future<void> updatePost(Post post) async {
    final db = await database;
    await db.update(
      'posts',
      post.toJson(),
      where: 'id = ?',
      whereArgs: [post.id],
    );
  }
  
  Future<void> deletePost(int id) async {
    final db = await database;
    await db.delete(
      'posts',
      where: 'id = ?',
      whereArgs: [id],
    );
  }
  
  Future<void> clearPosts() async {
    final db = await database;
    await db.delete('posts');
  }
}

class SqlitePostRepository implements PostRepository {
  final PostRepository remoteRepository;
  final DatabaseHelper dbHelper;
  
  SqlitePostRepository({
    required this.remoteRepository,
    required this.dbHelper,
  });
  
  @override
  Future<List<Post>> getPosts() async {
    try {
      // พยายามดึงจากฐานข้อมูลก่อน
      final cachedPosts = await dbHelper.getPosts();
      
      if (cachedPosts.isNotEmpty) {
        return cachedPosts;
      }
      
      // ถ้าไม่มีในแคช ดึงจาก API
      final remotePosts = await remoteRepository.getPosts();
      
      // บันทึกลงในฐานข้อมูล
      await dbHelper.insertPosts(remotePosts);
      
      return remotePosts;
    } catch (e) {
      // ถ้าเกิดข้อผิดพลาด ดึงจาก API
      return await remoteRepository.getPosts();
    }
  }
  
  // เมธอดอื่นๆ...
}
```

## การทดสอบ Network Calls

การทดสอบ Network Calls เป็นสิ่งสำคัญในการพัฒนาแอปพลิเคชัน เราสามารถใช้ Mock Objects เพื่อจำลองการเรียก API ได้

### การเขียน Unit Tests สำหรับ Repository

```dart
import 'package:test/test.dart';
import 'package:mockito/mockito.dart';
import 'package:mockito/annotations.dart';

// สร้าง Mock classes
@GenerateMocks([ApiService])
import 'post_repository_test.mocks.dart';

void main() {
  group('ApiPostRepository', () {
    late MockApiService mockApiService;
    late ApiPostRepository repository;
    
    setUp(() {
      mockApiService = MockApiService();
      repository = ApiPostRepository(apiService: mockApiService);
    });
    
    test('getPosts returns list of posts', () async {
      // กำหนดพฤติกรรมของ mock
      final posts = [
        Post(id: 1, title: 'Test 1', body: 'Test body 1', userId: 1),
        Post(id: 2, title: 'Test 2', body: 'Test body 2', userId: 1),
      ];
      
      when(mockApiService.getPosts()).thenAnswer((_) async => posts);
      
      // เรียกใช้เมธอดที่ต้องการทดสอบ
      final result = await repository.getPosts();
      
      // ตรวจสอบผลลัพธ์
      expect(result, equals(posts));
      verify(mockApiService.getPosts()).called(1);
    });
    
    test('getPost returns a post', () async {
      final post = Post(id: 1, title: 'Test', body: 'Test body', userId: 1);
      
      when(mockApiService.getPost(1)).thenAnswer((_) async => post);
      
      final result = await repository.getPost(1);
      
      expect(result, equals(post));
      verify(mockApiService.getPost(1)).called(1);
    });
    
    test('getPost throws exception when post not found', () async {
      when(mockApiService.getPost(999)).thenThrow(Exception('Post not found'));
      
      expect(() => repository.getPost(999), throwsException);
      verify(mockApiService.getPost(999)).called(1);
    });
  });
}
```

### การใช้ HTTP Mocks ในการทดสอบ

เราสามารถใช้แพ็คเกจ `http_mock_adapter` เพื่อจำลองการตอบกลับจาก HTTP requests:

```dart
import 'package:dio/dio.dart';
import 'package:http_mock_adapter/http_mock_adapter.dart';
import 'package:test/test.dart';

void main() {
  group('ApiService with Dio', () {
    late Dio dio;
    late DioAdapter dioAdapter;
    late ApiService apiService;
    
    setUp(() {
      dio = Dio();
      dioAdapter = DioAdapter(dio: dio);
      apiService = ApiService(dio: dio, baseUrl: 'https://jsonplaceholder.typicode.com');
    });
    
    test('getPosts returns list of posts', () async {
      final postsData = [
        {'id': 1, 'title': 'Test 1', 'body': 'Test body 1', 'userId': 1},
        {'id': 2, 'title': 'Test 2', 'body': 'Test body 2', 'userId': 1},
      ];
      
      dioAdapter.onGet(
        'https://jsonplaceholder.typicode.com/posts',
        (server) => server.reply(200, postsData),
      );
      
      final posts = await apiService.getPosts();
      
      expect(posts.length, equals(2));
      expect(posts[0].id, equals(1));
      expect(posts[0].title, equals('Test 1'));
      expect(posts[1].id, equals(2));
      expect(posts[1].title, equals('Test 2'));
    });
  });
}
```

## สรุป

การแยก Data Layer ออกจาก UI Layer ด้วย Repository Pattern และการใช้ State Management ที่เหมาะสมจะช่วยให้แอปพลิเคชันของเรามีโครงสร้างที่ดี ทดสอบได้ง่าย และบำรุงรักษาได้ง่ายในระยะยาว

โดยสรุป แนวทางปฏิบัติที่ดีในการทำ Networking ใน Flutter ประกอบด้วย:

1. **การแยก Data Layer** - ใช้ Repository Pattern เพื่อแยกโค้ดที่เกี่ยวกับการเข้าถึงข้อมูลออกจากส่วนอื่นๆ
2. **การจัดการสถานะ** - ใช้ State Management (เช่น Provider, Bloc) เพื่อจัดการสถานะการโหลดและข้อผิดพลาด
3. **การทำแคช** - เพิ่มระบบแคชเพื่อลดการใช้งานเครือข่ายและเพิ่มประสิทธิภาพ
4. **การทดสอบ** - เขียนทดสอบสำหรับ Repository และ API Service เพื่อให้มั่นใจว่าโค้ดทำงานถูกต้อง

การปฏิบัติตามแนวทางเหล่านี้จะช่วยให้เราสามารถพัฒนาแอปพลิเคชัน Flutter ที่มีคุณภาพสูง มีประสิทธิภาพดี และบำรุงรักษาได้ง่าย

