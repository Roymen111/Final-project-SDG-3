// main.dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

// Firebase
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_auth/firebase_auth.dart';

// Local DB
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';
import 'package:path_provider/path_provider.dart';

// Notifications
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:intl/intl.dart';
import 'dart:io';

// ========== MAIN ==========
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // requires Firebase config files
  await NotificationService().init(); // init local notifications
  runApp(const AppRoot());
}

// ========== THEME / APP STATE ==========
class AppState extends ChangeNotifier {
  bool _isDark = false;
  bool get isDark => _isDark;
  void toggleTheme() {
    _isDark = !_isDark;
    notifyListeners();
  }
}

class AppRoot extends StatelessWidget {
  const AppRoot({super.key});
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => AppState(),
      child: Consumer<AppState>(
        builder: (context, appState, _) {
          return MaterialApp(
            debugShowCheckedModeBanner: false,
            title: 'Health for All',
            theme: ThemeData(
              primarySwatch: Colors.green,
              brightness: Brightness.light,
              scaffoldBackgroundColor: Colors.grey[100],
            ),
            darkTheme: ThemeData(
              primarySwatch: Colors.green,
              brightness: Brightness.dark,
              scaffoldBackgroundColor: Colors.grey[900],
            ),
            themeMode: appState.isDark ? ThemeMode.dark : ThemeMode.light,
            home: const RootDecider(),
          );
        },
      ),
    );
  }
}

// If user signed in -> Dashboard else Auth
class RootDecider extends StatelessWidget {
  const RootDecider({super.key});

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<User?>(
      stream: FirebaseAuth.instance.authStateChanges(),
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const Scaffold(body: Center(child: CircularProgressIndicator()));
        }
        if (snapshot.hasData) {
          return const DashboardPage();
        } else {
          return const AuthPage();
        }
      },
    );
  }
}

// ======= NOTIFICATION SERVICE =========
class NotificationService {
  static final NotificationService _instance = NotificationService._internal();
  factory NotificationService() => _instance;
  NotificationService._internal();

  final FlutterLocalNotificationsPlugin _plugin = FlutterLocalNotificationsPlugin();

  Future<void> init() async {
    const androidInit = AndroidInitializationSettings('@mipmap/ic_launcher');
    final iosInit = DarwinInitializationSettings(
      requestSoundPermission: true,
      requestBadgePermission: true,
      requestAlertPermission: true,
    );
    final initSettings = InitializationSettings(android: androidInit, iOS: iosInit);
    await _plugin.initialize(initSettings);
  }

  Future<void> showDailyTip(int id, TimeOfDay time, String tip) async {
    final now = DateTime.now();
    final scheduled = DateTime(now.year, now.month, now.day, time.hour, time.minute);
    DateTime finalSchedule = scheduled.isBefore(now) ? scheduled.add(const Duration(days: 1)) : scheduled;

    final androidDetails = AndroidNotificationDetails('daily_tips', 'Daily Tips',
        importance: Importance.max, priority: Priority.high);
    final iosDetails = DarwinNotificationDetails();
    final details = NotificationDetails(android: androidDetails, iOS: iosDetails);

    await _plugin.zonedSchedule(
      id,
      'Health Tip',
      tip,
      tz.TZDateTime.from(finalSchedule, tz.local),
      details,
      androidAllowWhileIdle: true,
      uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,
      matchDateTimeComponents: DateTimeComponents.time, // repeat daily
    );
  }

  Future<void> cancelAll() async => _plugin.cancelAll();
}

// Important: zonedSchedule needs timezone package initialization
// Add in pubspec: timezone: ^0.9.0
// And ensure to initialize timezone database before using zonedSchedule.
// For brevity this example uses a single-show schedule via plugin's schedule method in many setups.
// If you want daily scheduled notifications reliably, init timezone package as per plugin docs.

// ============ AUTH PAGE =============
class AuthPage extends StatefulWidget {
  const AuthPage({super.key});
  @override
  State<AuthPage> createState() => _AuthPageState();
}

class _AuthPageState extends State<AuthPage> {
  final _formKey = GlobalKey<FormState>();
  final _email = TextEditingController();
  final _password = TextEditingController();
  bool _isLoading = false;
  bool _isLogin = true;

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;
    setState(() => _isLoading = true);
    try {
      if (_isLogin) {
        await FirebaseAuth.instance.signInWithEmailAndPassword(email: _email.text.trim(), password: _password.text.trim());
      } else {
        await FirebaseAuth.instance.createUserWithEmailAndPassword(email: _email.text.trim(), password: _password.text.trim());
      }
    } on FirebaseAuthException catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(e.message ?? 'Auth error')));
    } finally {
      if (mounted) setState(() => _isLoading = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Health for All — Sign in')),
      body: Center(
        child: Container(
          constraints: const BoxConstraints(maxWidth: 500),
          padding: const EdgeInsets.all(20),
          child: Form(
            key: _formKey,
            child: ListView(shrinkWrap: true, children: [
              TextFormField(
                controller: _email,
                decoration: const InputDecoration(labelText: 'Email'),
                validator: (v) => (v == null || !v.contains('@')) ? 'Enter valid email' : null,
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _password,
                obscureText: true,
                decoration: const InputDecoration(labelText: 'Password'),
                validator: (v) => (v == null || v.length < 6) ? 'Min 6 chars' : null,
              ),
              const SizedBox(height: 20),
              _isLoading ? const Center(child: CircularProgressIndicator()) : ElevatedButton(
                onPressed: _submit,
                child: Text(_isLogin ? 'Login' : 'Register'),
              ),
              TextButton(
                onPressed: () => setState(() => _isLogin = !_isLogin),
                child: Text(_isLogin ? 'Create account' : 'Have an account? Login'),
              ),
            ]),
          ),
        ),
      ),
    );
  }
}

// ============== DASHBOARD ============
class DashboardPage extends StatelessWidget {
  const DashboardPage({super.key});

  @override
  Widget build(BuildContext context) {
    final appState = Provider.of<AppState>(context, listen: false);
    return Scaffold(
      appBar: AppBar(
        title: const Text('Dashboard'),
        actions: [
          IconButton(
            icon: const Icon(Icons.exit_to_app),
            onPressed: () async {
              await FirebaseAuth.instance.signOut();
            },
            tooltip: 'Sign out',
          ),
          IconButton(
            icon: const Icon(Icons.settings),
            onPressed: () => Navigator.of(context).push(MaterialPageRoute(builder: (_) => const SettingsPage())),
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: GridView(
          gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2, crossAxisSpacing: 12, mainAxisSpacing: 12),
          children: [
            DashboardCard(
              icon: Icons.health_and_safety,
              title: 'Symptom Checker',
              color: Colors.greenAccent,
              onTap: () => Navigator.of(context).push(MaterialPageRoute(builder: (_) => const SymptomCheckerPage())),
            ),
            DashboardCard(
              icon: Icons.lightbulb,
              title: 'Health Tips',
              color: Colors.orangeAccent,
              onTap: () => Navigator.of(context).push(MaterialPageRoute(builder: (_) => const HealthTipsPage())),
            ),
            DashboardCard(
              icon: Icons.calendar_month,
              title: 'Appointments',
              color: Colors.blueAccent,
              onTap: () => Navigator.of(context).push(MaterialPageRoute(builder: (_) => const AppointmentsPage())),
            ),
            DashboardCard(
              icon: Icons.person,
              title: 'Profile',
              color: Colors.purpleAccent,
              onTap: () {},
            ),
          ],
        ),
      ),
    );
  }
}

// Simple dashboard tile used earlier
class DashboardCard extends StatelessWidget {
  final IconData icon;
  final String title;
  final Color color;
  final VoidCallback onTap;
  const DashboardCard({super.key, required this.icon, required this.title, required this.color, required this.onTap});
  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: onTap,
      borderRadius: BorderRadius.circular(14),
      child: Container(
        decoration: BoxDecoration(color: color, borderRadius: BorderRadius.circular(14)),
        padding: const EdgeInsets.all(12),
        child: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
          Icon(icon, size: 44, color: Colors.white),
          const SizedBox(height: 12),
          Text(title, style: const TextStyle(color: Colors.white, fontWeight: FontWeight.bold, fontSize: 16), textAlign: TextAlign.center),
        ]),
      ),
    );
  }
}

// ============ SYMPTOM CHECKER ===========
class SymptomCheckerPage extends StatefulWidget {
  const SymptomCheckerPage({super.key});
  @override
  State<SymptomCheckerPage> createState() => _SymptomCheckerPageState();
}

class _SymptomCheckerPageState extends State<SymptomCheckerPage> {
  final _formKey = GlobalKey<FormState>();
  final _controller = TextEditingController();
  String _result = '';
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Symptom Checker')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(children: [
          Form(
            key: _formKey,
            child: TextFormField(
              controller: _controller,
              decoration: const InputDecoration(labelText: 'Describe your symptom'),
              validator: (v) => (v == null || v.trim().isEmpty) ? 'Please enter a symptom' : null,
            ),
          ),
          const SizedBox(height: 16),
          ElevatedButton(onPressed: () {
            if (_formKey.currentState!.validate()) {
              setState(() { _result = 'This is an informational suggestion; please consult a doctor for diagnosis.'; });
            }
          }, child: const Text('Check')),
          const SizedBox(height: 16),
          AnimatedOpacity(duration: const Duration(milliseconds: 400), opacity: _result.isEmpty ? 0 : 1, child: Text(_result, style: const TextStyle(color: Colors.green, fontWeight: FontWeight.bold))),
        ]),
      ),
    );
  }
}

// ============ HEALTH TIPS PAGE ==========
class HealthTipsPage extends StatelessWidget {
  const HealthTipsPage({super.key});

  static const List<String> tips = [
    "Drink at least 8 glasses of water daily.",
    "Exercise for 30 minutes every day.",
    "Eat fruits and vegetables regularly.",
    "Get 7-8 hours of sleep every night.",
    "Wash hands frequently to prevent infections."
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Health Tips')),
      body: ListView.builder(
        padding: const EdgeInsets.all(16),
        itemCount: tips.length,
        itemBuilder: (context, i) {
          final tip = tips[i];
          return Card(
            margin: const EdgeInsets.symmetric(vertical: 8),
            shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
            child: ListTile(
              leading: const Icon(Icons.health_and_safety, color: Colors.green),
              title: Text(tip),
              trailing: IconButton(
                icon: const Icon(Icons.notifications_active),
                onPressed: () async {
                  // schedule a single-notification for demonstration at time+5s
                  final scheduled = DateTime.now().add(const Duration(seconds: 5));
                  final plugin = FlutterLocalNotificationsPlugin();
                  await plugin.zonedSchedule(
                    i,
                    'Health Tip',
                    tip,
                    tz.TZDateTime.from(scheduled, tz.local),
                    const NotificationDetails(android: AndroidNotificationDetails('tips', 'tips', importance: Importance.max)),
                    androidAllowWhileIdle: true,
                    uiLocalNotificationDateInterpretation: UILocalNotificationDateInterpretation.absoluteTime,
                  );
                  ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Tip scheduled in 5s (demo)')));
                },
              ),
            ),
          );
        },
      ),
    );
  }
}

// ============ APPOINTMENTS (sqflite) ============
class AppointmentsPage extends StatefulWidget {
  const AppointmentsPage({super.key});
  @override
  State<AppointmentsPage> createState() => _AppointmentsPageState();
}

class _AppointmentsPageState extends State<AppointmentsPage> {
  late DatabaseHelper _db;
  List<Appointment> _items = [];

  @override
  void initState() {
    super.initState();
    _db = DatabaseHelper();
    _load();
  }

  Future<void> _load() async {
    await _db.init();
    final items = await _db.getAll();
    if (mounted) setState(() => _items = items);
  }

  Future<void> _showAddDialog() async {
    final formKey = GlobalKey<FormState>();
    final titleCtrl = TextEditingController();
    final dateCtrl = TextEditingController();
    DateTime? picked;
    await showDialog(context: context, builder: (context) {
      return AlertDialog(
        title: const Text('New Appointment'),
        content: Form(
          key: formKey,
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            TextFormField(controller: titleCtrl, decoration: const InputDecoration(labelText: 'Title'), validator: (v)=>v==null||v.isEmpty?'Required':null),
            TextFormField(
              controller: dateCtrl,
              readOnly: true,
              decoration: const InputDecoration(labelText: 'Date & Time'),
              onTap: () async {
                final d = await showDatePicker(context: context, initialDate: DateTime.now(), firstDate: DateTime.now().subtract(const Duration(days: 1)), lastDate: DateTime.now().add(const Duration(days: 365)));
                if (d != null) {
                  final t = await showTimePicker(context: context, initialTime: TimeOfDay.now());
                  if (t != null) {
                    picked = DateTime(d.year, d.month, d.day, t.hour, t.minute);
                    dateCtrl.text = DateFormat.yMd().add_jm().format(picked!);
                  }
                }
              },
              validator: (v)=>v==null||v.isEmpty?'Pick date':null,
            ),
          ]),
        ),
        actions: [
          TextButton(onPressed: ()=>Navigator.of(context).pop(), child: const Text('Cancel')),
          ElevatedButton(
            onPressed: () async {
              if (!formKey.currentState!.validate()) return;
              final ap = Appointment(title: titleCtrl.text.trim(), datetime: picked!);
              await _db.insert(ap);
              Navigator.of(context).pop();
              await _load();
            },
            child: const Text('Save'),
          ),
        ],
      );
    });
  }

  Future<void> _delete(int id) async {
    await _db.delete(id);
    await _load();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Appointments'),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _showAddDialog,
        child: const Icon(Icons.add),
      ),
      body: _items.isEmpty ? const Center(child: Text('No appointments yet')) : ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: _items.length,
        itemBuilder: (context, i) {
          final a = _items[i];
          return Card(
            child: ListTile(
              title: Text(a.title),
              subtitle: Text(DateFormat.yMd().add_jm().format(a.datetime)),
              trailing: IconButton(icon: const Icon(Icons.delete), onPressed: ()=>_delete(a.id!)),
            ),
          );
        },
      ),
    );
  }
}

// ======= DB MODELS & HELPER =========
class Appointment {
  int? id;
  String title;
  DateTime datetime;
  Appointment({this.id, required this.title, required this.datetime});
  Map<String, dynamic> toMap() => {'id': id, 'title': title, 'datetime': datetime.toIso8601String()};
  static Appointment fromMap(Map<String, dynamic> m) => Appointment(id: m['id'] as int?, title: m['title'] as String, datetime: DateTime.parse(m['datetime'] as String));
}

class DatabaseHelper {
  static const _dbName = 'appointments.db';
  static const _table = 'appointments';
  Database? _db;
  Future<void> init() async {
    if (_db != null) return;
    final docs = await getApplicationDocumentsDirectory();
    final path = join(docs.path, _dbName);
    _db = await openDatabase(path, version: 1, onCreate: (db, v) async {
      await db.execute('CREATE TABLE $_table(id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT, datetime TEXT)');
    });
  }

  Future<int> insert(Appointment a) async {
    return await _db!.insert(_table, a.toMap());
  }

  Future<List<Appointment>> getAll() async {
    final rows = await _db!.query(_table, orderBy: 'datetime DESC');
    return rows.map((r) => Appointment.fromMap(r)).toList();
  }

  Future<int> delete(int id) async {
    return await _db!.delete(_table, where: 'id=?', whereArgs: [id]);
  }
}

// ============ SETTINGS PAGE ============
class SettingsPage extends StatelessWidget {
  const SettingsPage({super.key});
  @override
  Widget build(BuildContext context) {
    final appState = Provider.of<AppState>(context);
    return Scaffold(
      appBar: AppBar(title: const Text('Settings')),
      body: ListView(children: [
        SwitchListTile(
          title: const Text('Dark Mode'),
          value: appState.isDark,
          onChanged: (_) => appState.toggleTheme(),
        ),
        ListTile(
          title: const Text('Cancel all scheduled notifications'),
          onTap: () async {
            await NotificationService().cancelAll();
            ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Notifications cancelled')));
          },
        ),
      ]),
    );
  }
}
