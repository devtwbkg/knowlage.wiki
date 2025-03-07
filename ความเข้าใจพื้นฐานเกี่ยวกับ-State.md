# การจัดการ State ใน Flutter
## ความเข้าใจพื้นฐานเกี่ยวกับ State

ใน Flutter, State คือข้อมูลที่สามารถอ่านได้ขณะที่ widget กำลังสร้าง และสามารถเปลี่ยนแปลงได้ระหว่างการทำงานของแอปพลิเคชัน เมื่อ State เปลี่ยนแปลง จะทำให้ widget ที่เกี่ยวข้องถูกสร้างใหม่เพื่อแสดงค่าล่าสุด

### ประเภทของ State ใน Flutter

1. **Ephemeral State (Local State)**
   - เป็น State ที่ใช้ภายใน widget เดียว
   - มักจัดการด้วย `StatefulWidget` และ `setState()`
   - ไม่จำเป็นต้องแชร์กับส่วนอื่นของแอป
   - ตัวอย่าง: การควบคุมการแสดงผลหรือแอนิเมชัน, สถานะการเลือกใน widget เฉพาะที่

2. **App State (Shared State)**
   - เป็น State ที่ใช้ร่วมกันทั่วทั้งแอป
   - ต้องการระบบจัดการ State ที่ซับซ้อนกว่า
   - ตัวอย่าง: ข้อมูลผู้ใช้, ตะกร้าสินค้า, การตั้งค่าแอป

## การจัดการ Ephemeral State

### StatefulWidget

`StatefulWidget` เป็นวิธีพื้นฐานที่สุดในการจัดการ State ใน Flutter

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
        Text('คลิกไปแล้ว: $_counter ครั้ง'),
        ElevatedButton(
          onPressed: _incrementCounter,
          child: Text('เพิ่ม'),
        ),
      ],
    );
  }
}
```

ในตัวอย่างนี้:
- `_counter` คือ State ที่เก็บจำนวนครั้งที่ปุ่มถูกกด
- `setState()` แจ้ง Flutter ให้รู้ว่า State เปลี่ยนแปลงและต้องสร้าง widget ใหม่
- เมื่อปุ่มถูกกด `_counter` จะเพิ่มขึ้น และ UI จะอัปเดตเพื่อแสดงค่าใหม่

## การจัดการ App State

เมื่อต้องการแชร์ State ระหว่าง widget หลายตัว มีหลายวิธีที่สามารถใช้ได้:

### 1. InheritedWidget

`InheritedWidget` เป็นคลาสพื้นฐานที่ Flutter ใช้สำหรับส่งผ่านข้อมูลลงไปยัง widget ที่อยู่ลึกลงไปในต้นไม้ widget โดยไม่ต้องส่งผ่านพารามิเตอร์

```dart
class CounterInheritedWidget extends InheritedWidget {
  final int counter;
  final Function incrementCounter;

  CounterInheritedWidget({
    Key? key,
    required this.counter,
    required this.incrementCounter,
    required Widget child,
  }) : super(key: key, child: child);

  @override
  bool updateShouldNotify(CounterInheritedWidget oldWidget) {
    return oldWidget.counter != counter;
  }

  static CounterInheritedWidget? of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<CounterInheritedWidget>();
  }
}

// การใช้งาน
class CounterApp extends StatefulWidget {
  @override
  _CounterAppState createState() => _CounterAppState();
}

class _CounterAppState extends State<CounterApp> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return CounterInheritedWidget(
      counter: _counter,
      incrementCounter: _incrementCounter,
      child: MyApp(),
    );
  }
}

// Widget ที่ต้องการใช้ counter
class CounterDisplay extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final counterWidget = CounterInheritedWidget.of(context);
    return Text('คลิกไปแล้ว: ${counterWidget?.counter} ครั้ง');
  }
}

class CounterButton extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final counterWidget = CounterInheritedWidget.of(context);
    return ElevatedButton(
      onPressed: () => counterWidget?.incrementCounter(),
      child: Text('เพิ่ม'),
    );
  }
}
```

### 2. Provider

`Provider` เป็นแพ็คเกจที่นิยมใช้มากสำหรับการจัดการ State ซึ่งสร้างขึ้นบน `InheritedWidget` แต่ใช้งานง่ายกว่า

```dart
// ติดตั้ง provider ใน pubspec.yaml
// provider: ^6.0.0

// สร้าง Model
class CounterModel extends ChangeNotifier {
  int _counter = 0;
  
  int get counter => _counter;
  
  void increment() {
    _counter++;
    notifyListeners();
  }
}

// การตั้งค่า Provider
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (context) => CounterModel(),
      child: MyApp(),
    ),
  );
}

// การใช้งานใน Widget
class CounterDisplay extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer<CounterModel>(
      builder: (context, counterModel, child) {
        return Text('คลิกไปแล้ว: ${counterModel.counter} ครั้ง');
      },
    );
  }
}

class CounterButton extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => Provider.of<CounterModel>(context, listen: false).increment(),
      child: Text('เพิ่ม'),
    );
  }
}
```

### 3. Riverpod

Riverpod เป็นแพ็คเกจจัดการ State ที่พัฒนาต่อจาก Provider โดยแก้ไขข้อจำกัดบางประการและมีฟีเจอร์เพิ่มเติม

```dart
// ติดตั้ง flutter_riverpod ใน pubspec.yaml
// flutter_riverpod: ^2.0.0

// สร้าง Provider
final counterProvider = StateNotifierProvider<CounterNotifier, int>((ref) {
  return CounterNotifier();
});

class CounterNotifier extends StateNotifier<int> {
  CounterNotifier() : super(0);
  
  void increment() => state = state + 1;
}

// การตั้งค่า Riverpod
void main() {
  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}

// การใช้งานใน Widget
class CounterDisplay extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final counter = ref.watch(counterProvider);
    return Text('คลิกไปแล้ว: $counter ครั้ง');
  }
}

class CounterButton extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return ElevatedButton(
      onPressed: () => ref.read(counterProvider.notifier).increment(),
      child: Text('เพิ่ม'),
    );
  }
}
```

### 4. Bloc

BLoC (Business Logic Component) เป็นรูปแบบการจัดการ State ที่แยกตรรกะทางธุรกิจออกจาก UI อย่างชัดเจน เหมาะสำหรับแอปขนาดใหญ่

```dart
// ติดตั้ง flutter_bloc ใน pubspec.yaml
// flutter_bloc: ^8.0.0

// กำหนด Events
abstract class CounterEvent {}
class IncrementEvent extends CounterEvent {}

// สร้าง Bloc
class CounterBloc extends Bloc<CounterEvent, int> {
  CounterBloc() : super(0) {
    on<IncrementEvent>((event, emit) {
      emit(state + 1);
    });
  }
}

// การตั้งค่า BLoC
void main() {
  runApp(
    BlocProvider(
      create: (context) => CounterBloc(),
      child: MyApp(),
    ),
  );
}

// การใช้งานใน Widget
class CounterDisplay extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<CounterBloc, int>(
      builder: (context, counter) {
        return Text('คลิกไปแล้ว: $counter ครั้ง');
      },
    );
  }
}

class CounterButton extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => context.read<CounterBloc>().add(IncrementEvent()),
      child: Text('เพิ่ม'),
    );
  }
}
```

### 5. GetX

GetX เป็นแพ็คเกจที่รวมการจัดการ State, การนำทาง และการฉีด dependency ไว้ด้วยกัน

```dart
// ติดตั้ง get ใน pubspec.yaml
// get: ^4.6.0

// สร้าง Controller
class CounterController extends GetxController {
  var counter = 0.obs;
  
  void increment() => counter++;
}

// การตั้งค่า GetX
void main() {
  runApp(GetMaterialApp(home: MyApp()));
}

// การใช้งานใน Widget
class CounterDisplay extends StatelessWidget {
  final CounterController controller = Get.put(CounterController());
  
  @override
  Widget build(BuildContext context) {
    return Obx(() => Text('คลิกไปแล้ว: ${controller.counter.value} ครั้ง'));
  }
}

class CounterButton extends StatelessWidget {
  final CounterController controller = Get.find<CounterController>();
  
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => controller.increment(),
      child: Text('เพิ่ม'),
    );
  }
}
```

## ตัวอย่างแอปพลิเคชันจริง: รายการสินค้า (Shopping List)

เพื่อให้เข้าใจการจัดการ State ในแอปพลิเคชันจริง ลองดูตัวอย่างแอปรายการสินค้าโดยใช้ Provider:

```dart
// Model
class Product {
  final String id;
  final String name;
  final double price;
  int quantity;

  Product({
    required this.id,
    required this.name,
    required this.price,
    this.quantity = 1,
  });
}

class CartModel extends ChangeNotifier {
  final List<Product> _items = [];

  List<Product> get items => _items;
  
  double get totalPrice => _items.fold(
    0, (total, product) => total + (product.price * product.quantity)
  );

  void addProduct(Product product) {
    // ตรวจสอบว่ามีสินค้านี้ในตะกร้าแล้วหรือไม่
    int index = _items.indexWhere((item) => item.id == product.id);
    
    if (index != -1) {
      // ถ้ามีแล้ว ให้เพิ่มจำนวน
      _items[index].quantity++;
    } else {
      // ถ้ายังไม่มี ให้เพิ่มสินค้าใหม่
      _items.add(product);
    }
    notifyListeners();
  }

  void removeProduct(String id) {
    _items.removeWhere((product) => product.id == id);
    notifyListeners();
  }

  void updateQuantity(String id, int quantity) {
    int index = _items.indexWhere((item) => item.id == id);
    if (index != -1) {
      _items[index].quantity = quantity;
      if (_items[index].quantity <= 0) {
        _items.removeAt(index);
      }
      notifyListeners();
    }
  }

  void clearCart() {
    _items.clear();
    notifyListeners();
  }
}

// หน้าจอแสดงรายการสินค้า
class ProductListScreen extends StatelessWidget {
  final List<Product> availableProducts = [
    Product(id: '1', name: 'กางเกงยีนส์', price: 1500),
    Product(id: '2', name: 'เสื้อเชิ้ต', price: 800),
    Product(id: '3', name: 'รองเท้าผ้าใบ', price: 2500),
    Product(id: '4', name: 'หมวกแก๊ป', price: 350),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('ร้านค้าออนไลน์')),
      body: ListView.builder(
        itemCount: availableProducts.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(availableProducts[index].name),
            subtitle: Text('฿${availableProducts[index].price}'),
            trailing: IconButton(
              icon: Icon(Icons.add_shopping_cart),
              onPressed: () {
                Provider.of<CartModel>(context, listen: false)
                    .addProduct(availableProducts[index]);
                ScaffoldMessenger.of(context).showSnackBar(
                  SnackBar(content: Text('เพิ่ม ${availableProducts[index].name} ลงในตะกร้าแล้ว')),
                );
              },
            ),
          );
        },
      ),
      floatingActionButton: Consumer<CartModel>(
        builder: (context, cart, child) {
          return FloatingActionButton.extended(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => CartScreen()),
              );
            },
            label: Text('ตะกร้า (${cart.items.length})'),
            icon: Icon(Icons.shopping_cart),
          );
        },
      ),
    );
  }
}

// หน้าจอตะกร้าสินค้า
class CartScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('ตะกร้าสินค้า')),
      body: Consumer<CartModel>(
        builder: (context, cart, child) {
          if (cart.items.isEmpty) {
            return Center(child: Text('ไม่มีสินค้าในตะกร้า'));
          }
          
          return ListView.builder(
            itemCount: cart.items.length,
            itemBuilder: (context, index) {
              final product = cart.items[index];
              return ListTile(
                title: Text(product.name),
                subtitle: Text('฿${product.price} x ${product.quantity}'),
                trailing: Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    IconButton(
                      icon: Icon(Icons.remove),
                      onPressed: () {
                        cart.updateQuantity(product.id, product.quantity - 1);
                      },
                    ),
                    Text('${product.quantity}'),
                    IconButton(
                      icon: Icon(Icons.add),
                      onPressed: () {
                        cart.updateQuantity(product.id, product.quantity + 1);
                      },
                    ),
                    IconButton(
                      icon: Icon(Icons.delete),
                      onPressed: () {
                        cart.removeProduct(product.id);
                      },
                    ),
                  ],
                ),
              );
            },
          );
        },
      ),
      bottomNavigationBar: Consumer<CartModel>(
        builder: (context, cart, child) {
          return Container(
            padding: EdgeInsets.all(16),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text('รวมทั้งสิ้น: ฿${cart.totalPrice.toStringAsFixed(2)}',
                    style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                ElevatedButton(
                  onPressed: cart.items.isEmpty
                      ? null
                      : () {
                          cart.clearCart();
                          Navigator.pop(context);
                          ScaffoldMessenger.of(context).showSnackBar(
                            SnackBar(content: Text('ชำระเงินเรียบร้อยแล้ว')),
                          );
                        },
                  child: Text('ชำระเงิน'),
                ),
              ],
            ),
          );
        },
      ),
    );
  }
}

// การตั้งค่าในแอปหลัก
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (context) => CartModel(),
      child: MaterialApp(
        title: 'Shopping App',
        theme: ThemeData(primarySwatch: Colors.blue),
        home: ProductListScreen(),
      ),
    ),
  );
}
```

## การเลือกวิธีจัดการ State ที่เหมาะสม

การเลือกวิธีจัดการ State ขึ้นอยู่กับขนาดและความซับซ้อนของแอปพลิเคชัน:

1. **สำหรับ widget เดี่ยวที่มี state เฉพาะตัว**: `StatefulWidget` และ `setState()`
2. **สำหรับ state ที่ต้องแชร์ระหว่าง widget น้อย ๆ**: `InheritedWidget` หรือ `Provider`
3. **สำหรับแอปขนาดกลาง**: `Provider` หรือ `Riverpod`
4. **สำหรับแอปขนาดใหญ่ที่มีตรรกะทางธุรกิจซับซ้อน**: `BLoC` หรือ `Redux`
5. **สำหรับการพัฒนาแอปอย่างรวดเร็ว**: `GetX`

## บทสรุป

การจัดการ State ที่ดีเป็นส่วนสำคัญของการพัฒนาแอป Flutter ที่มีประสิทธิภาพ เลือกวิธีที่เหมาะสมกับขนาดและความซับซ้อนของแอปพลิเคชันของคุณ และจัดโครงสร้างโค้ดให้ชัดเจนเพื่อให้สามารถบำรุงรักษาได้ง่ายในระยะยาว

จำไว้ว่า:
- ใช้ `StatefulWidget` สำหรับ state ที่ใช้เฉพาะที่
- ใช้ solution ที่เหมาะสมสำหรับ state ที่ต้องแชร์ทั่วทั้งแอป
- แยก UI ออกจากตรรกะทางธุรกิจเพื่อให้โค้ดทดสอบได้และบำรุงรักษาง่าย
- พิจารณาประสิทธิภาพและความง่ายในการใช้งานเมื่อเลือกวิธีจัดการ state
