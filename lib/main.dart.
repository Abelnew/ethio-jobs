import 'package:flutter/material.dart';
import 'package:google_mobile_ads/google_mobile_ads.dart';
import 'package:shared_preferences/shared_preferences.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await MobileAds.instance.initialize();
  runApp(const EthioJobsApp());
}

class Job {
  final String id, titleEn, titleAm, companyEn, companyAm, locationEn, locationAm;
  final String type, deadline, source, descriptionEn, descriptionAm;
  final bool government, verified;

  const Job({
    required this.id, required this.titleEn, required this.titleAm,
    required this.companyEn, required this.companyAm,
    required this.locationEn, required this.locationAm,
    required this.type, required this.deadline, required this.source,
    required this.descriptionEn, required this.descriptionAm,
    required this.government, required this.verified,
  });
}

const demoJobs = <Job>[
  Job(
    id: 'demo-1', titleEn: 'Junior Accountant', titleAm: 'ጀማሪ አካውንታንት',
    companyEn: 'Example Public Institution', companyAm: 'ምሳሌ የመንግሥት ተቋም',
    locationEn: 'Addis Ababa', locationAm: 'አዲስ አበባ',
    type: 'Full time', deadline: 'Example: 30 Jan 2027',
    source: 'Demo listing — replace with the original employer notice.',
    descriptionEn: 'This is sample content for the app preview. Replace it with a current vacancy and link to the original employer announcement.',
    descriptionAm: 'ይህ ለመተግበሪያው ሙከራ የተዘጋጀ ምሳሌ ነው። በእውነተኛ የሥራ ማስታወቂያና በዋናው ምንጭ ሊንክ ይተኩት።',
    government: true, verified: false,
  ),
  Job(
    id: 'demo-2', titleEn: 'Customer Service Officer', titleAm: 'የደንበኞች አገልግሎት ባለሙያ',
    companyEn: 'Example Private Company', companyAm: 'ምሳሌ የግል ድርጅት',
    locationEn: 'Adama', locationAm: 'አዳማ',
    type: 'Full time', deadline: 'Example: 5 Feb 2027',
    source: 'Demo listing — replace with the original employer notice.',
    descriptionEn: 'Sample private-sector vacancy. Add the employer requirements, application instructions, and original source before publishing.',
    descriptionAm: 'የግል ዘርፍ ምሳሌ ማስታወቂያ። ከማተምዎ በፊት መስፈርቶችን፣ የማመልከቻ መመሪያንና ዋናውን ምንጭ ያክሉ።',
    government: false, verified: false,
  ),
];

class EthioJobsApp extends StatefulWidget {
  const EthioJobsApp({super.key});
  @override
  State<EthioJobsApp> createState() => _EthioJobsAppState();
}

class _EthioJobsAppState extends State<EthioJobsApp> {
  bool amharic = false;
  final Set<String> saved = {};
  @override
  void initState() {
    super.initState();
    _loadSaved();
  }
  Future<void> _loadSaved() async {
    final prefs = await SharedPreferences.getInstance();
    setState(() => saved.addAll(prefs.getStringList('saved_jobs') ?? []));
  }
  Future<void> _toggleSaved(String id) async {
    setState(() => saved.contains(id) ? saved.remove(id) : saved.add(id));
    final prefs = await SharedPreferences.getInstance();
    await prefs.setStringList('saved_jobs', saved.toList());
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Ethio Jobs',
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF1557A6)),
        scaffoldBackgroundColor: const Color(0xFFF5F7FB),
        appBarTheme: const AppBarTheme(backgroundColor: Colors.white, foregroundColor: Color(0xFF102A43)),
      ),
      home: JobsHome(
        amharic: amharic,
        onLanguageChanged: (v) => setState(() => amharic = v),
        saved: saved,
        onToggleSaved: _toggleSaved,
      ),
    );
  }
}

class JobsHome extends StatefulWidget {
  final bool amharic;
  final ValueChanged<bool> onLanguageChanged;
  final Set<String> saved;
  final ValueChanged<String> onToggleSaved;
  const JobsHome({super.key, required this.amharic, required this.onLanguageChanged,
    required this.saved, required this.onToggleSaved});
  @override
  State<JobsHome> createState() => _JobsHomeState();
}

class _JobsHomeState extends State<JobsHome> {
  final search = TextEditingController();
  String category = 'all';
  int tab = 0;
  @override
  void dispose() { search.dispose(); super.dispose(); }

  String tr(String en, String am) => widget.amharic ? am : en;

  @override
  Widget build(BuildContext context) {
    final q = search.text.toLowerCase();
    final jobs = demoJobs.where((j) {
      final matchesCategory = category == 'all' ||
          (category == 'government' && j.government) ||
          (category == 'private' && !j.government);
      final matchesSaved = tab != 1 || widget.saved.contains(j.id);
      final haystack = '${j.titleEn} ${j.titleAm} ${j.companyEn} ${j.companyAm} ${j.locationEn}'.toLowerCase();
      return matchesCategory && matchesSaved && haystack.contains(q);
    }).toList();

    return Scaffold(
      appBar: AppBar(
        title: Row(children: [
          Container(width: 36, height: 36, decoration: BoxDecoration(
            color: const Color(0xFF1557A6), borderRadius: BorderRadius.circular(11)),
            child: const Icon(Icons.work_outline, color: Colors.white)),
          const SizedBox(width: 10),
          const Text('Ethio Jobs', style: TextStyle(fontWeight: FontWeight.w800)),
        ]),
        actions: [
          TextButton(
            onPressed: () => widget.onLanguageChanged(!widget.amharic),
            child: Text(widget.amharic ? 'English' : 'አማርኛ',
              style: const TextStyle(fontWeight: FontWeight.bold)),
          ),
        ],
      ),
      body: SafeArea(child: Column(children: [
        Expanded(child: ListView(padding: const EdgeInsets.fromLTRB(16, 14, 16, 12), children: [
          Text(tr('Find your next opportunity', 'ቀጣዩን የሥራ ዕድል ያግኙ'),
            style: const TextStyle(fontSize: 24, fontWeight: FontWeight.w800, color: Color(0xFF102A43))),
          const SizedBox(height: 5),
          Text(tr('Government and private jobs across Ethiopia', 'በመላው ኢትዮጵያ የመንግሥትና የግል ሥራዎች'),
            style: TextStyle(color: Colors.blueGrey.shade600)),
          const SizedBox(height: 18),
          TextField(
            controller: search,
            onChanged: (_) => setState(() {}),
            decoration: InputDecoration(
              hintText: tr('Search job, company or city', 'ሥራ፣ ድርጅት ወይም ከተማ ይፈልጉ'),
              prefixIcon: const Icon(Icons.search),
              filled: true, fillColor: Colors.white,
              border: OutlineInputBorder(borderRadius: BorderRadius.circular(15), borderSide: BorderSide.none),
            ),
          ),
          const SizedBox(height: 16),
          Wrap(spacing: 8, runSpacing: 8, children: [
            _chip(tr('All jobs', 'ሁሉም'), 'all'),
            _chip(tr('Government', 'የመንግሥት'), 'government'),
            _chip(tr('Private', 'የግል'), 'private'),
          ]),
          const SizedBox(height: 20),
          Row(children: [
            Expanded(child: Text(tab == 1 ? tr('Saved jobs', 'የተቀመጡ ሥራዎች') : tr('Latest vacancies', 'አዳዲስ የሥራ ማስታወቂያዎች'),
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w800))),
            Text('${jobs.length} ${tr('jobs', 'ሥራዎች')}', style: TextStyle(color: Colors.blueGrey.shade600)),
          ]),
          const SizedBox(height: 10),
          if (jobs.isEmpty)
            Padding(padding: const EdgeInsets.all(28), child: Center(
              child: Text(tr('No matching jobs yet.', 'ምንም ተዛማጅ ሥራ አልተገኘም።'))))
          else
            ...jobs.map((job) => JobCard(
              job: job, amharic: widget.amharic,
              isSaved: widget.saved.contains(job.id),
              onSave: () => widget.onToggleSaved(job.id),
            )),
          const SizedBox(height: 8),
          const Text('Advertisement', textAlign: TextAlign.center,
            style: TextStyle(fontSize: 11, color: Colors.blueGrey)),
          const SizedBox(height: 6),
          const AdPlaceholder(),
          const SizedBox(height: 12),
          Text(tr('Demo content: replace sample listings with verified, current vacancies before release.',
              'የሙከራ ይዘት፦ ከማተምዎ በፊት ምሳሌዎቹን በተረጋገጡና ወቅታዊ ማስታወቂያዎች ይተኩ።'),
            style: TextStyle(fontSize: 12, color: Colors.blueGrey.shade600)),
        ])),
        NavigationBar(
          selectedIndex: tab,
          onDestinationSelected: (v) => setState(() => tab = v),
          destinations: [
            NavigationDestination(icon: const Icon(Icons.work_outline), label: tr('Jobs', 'ሥራዎች')),
            NavigationDestination(icon: const Icon(Icons.bookmark_border), label: tr('Saved', 'የተቀመጡ')),
          ],
        ),
      ])),
    );
  }

  Widget _chip(String label, String value) => ChoiceChip(
    label: Text(label), selected: category == value,
    onSelected: (_) => setState(() => category = value),
  );
}

class JobCard extends StatelessWidget {
  final Job job;
  final bool amharic, isSaved;
  final VoidCallback onSave;
  const JobCard({super.key, required this.job, required this.amharic,
    required this.isSaved, required this.onSave});

  @override
  Widget build(BuildContext context) {
    final title = amharic ? job.titleAm : job.titleEn;
    final company = amharic ? job.companyAm : job.companyEn;
    final location = amharic ? job.locationAm : job.locationEn;
    return Card(
      color: Colors.white, elevation: 0, margin: const EdgeInsets.only(bottom: 10),
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16),
        side: BorderSide(color: Colors.blueGrey.shade50)),
      child: InkWell(
        borderRadius: BorderRadius.circular(16),
        onTap: () => Navigator.push(context, MaterialPageRoute(builder: (_) =>
          JobDetails(job: job, amharic: amharic))),
        child: Padding(padding: const EdgeInsets.all(14), child: Row(crossAxisAlignment: CrossAxisAlignment.start, children: [
          Container(width: 44, height: 44, decoration: BoxDecoration(
            color: const Color(0xFFEAF2FF), borderRadius: BorderRadius.circular(12)),
            child: Icon(job.government ? Icons.account_balance_outlined : Icons.business_outlined,
              color: const Color(0xFF1557A6))),
          const SizedBox(width: 12),
          Expanded(child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
            Text(title, style: const TextStyle(fontWeight: FontWeight.w800, fontSize: 15)),
            const SizedBox(height: 4),
            Text(company, style: TextStyle(color: Colors.blueGrey.shade700, fontSize: 13)),
            const SizedBox(height: 8),
            Wrap(spacing: 6, children: [
              _tag(location), _tag(job.government ? (amharic ? 'መንግሥት' : 'Government') : (amharic ? 'የግል' : 'Private')),
            ]),
            const SizedBox(height: 7),
            Text('${amharic ? 'የመጨረሻ ቀን' : 'Deadline'}: ${job.deadline}',
              style: TextStyle(fontSize: 11, color: Colors.blueGrey.shade600)),
          ])),
          IconButton(onPressed: onSave, icon: Icon(isSaved ? Icons.bookmark : Icons.bookmark_border,
            color: const Color(0xFF1557A6))),
        ])),
      ),
    );
  }

  Widget _tag(String text) => Container(
    padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
    decoration: BoxDecoration(color: const Color(0xFFF0F4FA), borderRadius: BorderRadius.circular(20)),
    child: Text(text, style: const TextStyle(fontSize: 10, color: Color(0xFF38516B))),
  );
}

class JobDetails extends StatelessWidget {
  final Job job;
  final bool amharic;
  const JobDetails({super.key, required this.job, required this.amharic});
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(amharic ? 'የሥራ ዝርዝር' : 'Job details')),
      body: ListView(padding: const EdgeInsets.all(18), children: [
        Text(amharic ? job.titleAm : job.titleEn,
          style: const TextStyle(fontSize: 23, fontWeight: FontWeight.w800)),
        const SizedBox(height: 8),
        Text(amharic ? job.companyAm : job.companyEn),
        const SizedBox(height: 20),
        _line(Icons.location_on_outlined, amharic ? job.locationAm : job.locationEn),
        _line(Icons.event_outlined, '${amharic ? 'የመጨረሻ ቀን' : 'Deadline'}: ${job.deadline}'),
        _line(Icons.category_outlined, job.type),
        const SizedBox(height: 20),
        Text(amharic ? 'ስለ ሥራው' : 'About this job',
          style: const TextStyle(fontWeight: FontWeight.w800, fontSize: 17)),
        const SizedBox(height: 8),
        Text(amharic ? job.descriptionAm : job.descriptionEn),
        const SizedBox(height: 20),
        Text(amharic ? 'ምንጭ' : 'Source', style: const TextStyle(fontWeight: FontWeight.w800)),
        const SizedBox(height: 6),
        Text(job.source),
        const SizedBox(height: 16),
        Container(padding: const EdgeInsets.all(12),
          decoration: BoxDecoration(color: Colors.orange.shade50, borderRadius: BorderRadius.circular(12)),
          child: Text(amharic
            ? 'ማሳሰቢያ፦ ይህ የሙከራ ማስታወቂያ ነው። ከማመልከትዎ በፊት ከቀጣሪው ዋና ምንጭ ያረጋግጡ።'
            : 'Notice: This is a demo listing. Confirm the vacancy with the original employer before applying.')),
      ]),
    );
  }
  Widget _line(IconData icon, String text) => Padding(
    padding: const EdgeInsets.only(bottom: 10),
    child: Row(children: [Icon(icon, size: 19, color: const Color(0xFF1557A6)),
      const SizedBox(width: 9), Expanded(child: Text(text))]),
  );
}

class AdPlaceholder extends StatelessWidget {
  const AdPlaceholder({super.key});
  @override
  Widget build(BuildContext context) => Container(
    height: 62, width: double.infinity,
    decoration: BoxDecoration(color: Colors.white, borderRadius: BorderRadius.circular(12),
      border: Border.all(color: Colors.blueGrey.shade100)),
    child: const Center(child: Text('AdMob banner will appear here after setup',
      style: TextStyle(color: Colors.blueGrey, fontSize: 12))),
  );
}
