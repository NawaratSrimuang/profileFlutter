import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

const pink = Color(0xFFE936E9);

// ===== ใส่รูปของคุณตรงนี้ =====
// เปลี่ยน null เป็น AssetImage('assets/profile.png')
const ImageProvider? myImage = AssetImage('assets/profile.jpg');
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: PhonePreview(),
    );
  }
}

// พื้นหลังสีเทา + กรอบโทรศัพท์
class PhonePreview extends StatelessWidget {
  const PhonePreview({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFFEEEEEE),
      body: Center(
        child: FittedBox(
          fit: BoxFit.scaleDown,
          child: Container(
            width: 376,
            height: 650,
            padding: const EdgeInsets.all(8),
            decoration: BoxDecoration(
              color: const Color(0xFF111111),
              borderRadius: BorderRadius.circular(40),
              boxShadow: const [BoxShadow(color: Colors.black38, blurRadius: 10)],
            ),
            child: ClipRRect(
              borderRadius: BorderRadius.circular(32),
              child: const ProfilePage(),
            ),
          ),
        ),
      ),
    );
  }
}

class ProfilePage extends StatelessWidget {
  const ProfilePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // แถบสถานะจำลอง
        Container(
          height: 28,
          color: pink,
          padding: const EdgeInsets.symmetric(horizontal: 12),
          child: Row(
            children: [
              const Text('10:30', style: TextStyle(fontSize: 11, color: Colors.white)),
              const Expanded(
                child: Center(
                  child: CircleAvatar(radius: 6.5, backgroundColor: Colors.black),
                ),
              ),
              const Icon(Icons.wifi, size: 10, color: Colors.white),
              const SizedBox(width: 2),
              const Icon(Icons.battery_full, size: 10, color: Colors.white),
            ],
          ),
        ),
        Expanded(
          child: Scaffold(
            backgroundColor: Colors.white,
            appBar: AppBar(
              primary: false,
              backgroundColor: pink,
              centerTitle: true,
              title: const Text(
                'Layout Practice',
                style: TextStyle(fontSize: 19, fontWeight: FontWeight.bold, color: Colors.white),
              ),
            ),
            body: Padding(
              padding: const EdgeInsets.all(20),
              child: Column(
                children: [
                  // ส่วนโปรไฟล์
                  Row(
                    children: [
                      CircleAvatar(
                        radius: 40,
                        backgroundColor: const Color(0xFFEEEEEE),
                        backgroundImage: myImage,
                        child: myImage == null
                            ? const Icon(Icons.add_a_photo, color: Colors.grey)
                            : null,
                      ),
                      const SizedBox(width: 20),
                      const Expanded(
                        child: Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Text('Nawarat Srimuang', style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
                            Text('Flutter Learner', style: TextStyle(fontSize: 14, color: Colors.grey)),
                          ],
                        ),
                      ),
                    ],
                  ),
                  const SizedBox(height: 20),
                  // การ์ด 2 ใบ
                  Row(
                    children: [
                      buildCard(Icons.bookmark_border, const Color(0xFF0D47A1), '7', 'My Subjects'),
                      const SizedBox(width: 20),
                      buildCard(Icons.star, const Color(0xFFFFD600), '16', 'Completed'),
                    ],
                  ),
                  const SizedBox(height: 20),
                  // ปุ่ม 2 ปุ่ม
                  Row(
                    children: [
                      buildButton(Icons.play_arrow, 12, 'Start'),
                      const SizedBox(width: 20),
                      buildButton(Icons.bar_chart, 22, 'Progress'),
                    ],
                  ),
                ],
              ),
            ),
          ),
        ),
      ],
    );
  }

  Widget buildCard(IconData icon, Color color, String number, String label) {
    return Container(
      width: 150,
      height: 150,
      child: DecoratedBox(
        decoration: BoxDecoration(
          color: Colors.blue.shade50,
          borderRadius: BorderRadius.circular(12),
        ),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(icon, size: 30, color: color),
            Text(number, style: const TextStyle(fontSize: 25, height: 1.1, fontWeight: FontWeight.bold)),
            Text(label, style: const TextStyle(fontSize: 14, height: 1.2, fontWeight: FontWeight.bold)),
          ],
        ),
      ),
    );
  }

  Widget buildButton(IconData icon, double iconSize, String label) {
    return SizedBox(
      width: 150,
      height: 50,
      child: SizedBox.expand(
        child: TextButton.icon(
          onPressed: () {},
          icon: Icon(icon, size: iconSize),
          label: Text(label, style: const TextStyle(fontSize: 14)),
          style: TextButton.styleFrom(
            backgroundColor: pink,
            foregroundColor: Colors.white,
            padding: EdgeInsets.zero,
            shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(8)),
          ),
        ),
      ),
    );
  }
}
