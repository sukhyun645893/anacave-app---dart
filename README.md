import 'dart:convert';
import 'dart:io';
import 'package:async/async.dart';
import 'package:flutter/material.dart';
import 'package:path/path.dart';
import 'anacon.dart';
import 'bestpost.dart';
import 'chapterpage.dart';
import 'config.dart';
import 'channel.dart';
import 'postdetail.dart';
import 'searchpage.dart';
import 'settingpage.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:http/http.dart' as http;
import 'dart:collection';
import 'dart:async';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
 
  final List<Config> config = [
    Config(
      name: '한국, 한국어',
      text1: '설정, 로그인',
      text2: '환영합니다',
      text3: '배경화면 선택하기',
      text4: '로그인',
      text5: 'kor.chan',
      text6: '실시간 베스트',
      text7: '실시간 인기있는 챕터',
      text8: '언어/채널 바꾸기',
      text9: '아나콘',
      text10: '인기 아나콘',
      text11: '아나콘 제작',
      text12: '아나콘 설명',
      text13: '에러 발생',
      text14: '실시간 글로벌 베스트',
      text15: '일반글',
      text16: '개념글',
      text17: '추천',
      text18: '비추천',
      text19: '챕터',
      text20: '채널',
      text21: '댓글 추가...',
      text22: '아직 댓글이 없음'
    ),
    Config(
      name: 'Us, english',
      text1: 'setting, login',
      text2: 'welcome',
      text3: 'Choose wallpaper',
      text4: 'login',
      text5: 'Us.chan',
      text6: 'popular',
      text7: 'Real-time popular chapter',
      text8: 'language/channel change',
      text9: 'anacon',
      text10: 'best anacon',
      text11: 'make anacon',
      text12: 'explain this anacon',
      text13: 'error',
      text14: 'global best',
      text15: 'normal post',
      text16: 'best post',
      text17: 'recommend',
      text18: 'disrecommend',
      text19: 'chapters',
      text20: 'channel',
      text21: 'comment...',
      text22: 'No comment'
    ),
  ];
  final pref = await SharedPreferences.getInstance();
  final finishloading = pref.getBool('finishloading');
  final mainchannel = pref.getString('mainchannel');
  print('finishloading이 어떻게 뜨나 관찰');
  print(finishloading.toString());

  final Config conconfig = config.firstWhere(
    (e) => e.name == mainchannel,
    orElse: () => config.first,
  );

  runApp(
    MaterialApp(
      debugShowCheckedModeBanner: false,
      home: (finishloading ?? false)
          ? Myapp(config: conconfig, configs: config)
          : loadingpage(),
    ),
  );
}

class loadingpage extends StatefulWidget {
  State<loadingpage> createState() => loadingpageState();
}

//처음 언어선택 화면
class loadingpageState extends State<loadingpage> {
  bool isLoggedIn = false;

  final List<Config> config = [
    Config(
      name: '한국, 한국어',
      text1: '설정, 로그인',
      text2: '환영합니다',
      text3: '배경화면 선택하기',
      text4: '로그인',
      text5: 'kor.chan',
      text6: '실시간 베스트',
      text7: '실시간 인기있는 챕터',
      text8: '언어/채널 바꾸기',
      text9: '아나콘',
      text10: '인기 아나콘',
      text11: '아나콘 제작',
      text12: '아나콘 설명',
      text13: '에러 발생',
      text14: '실시간 글로벌 베스트',
      text15: '일반글',
      text16: '개념글',
      text17: '추천',
      text18: '비추천',
      text19: '챕터',
      text20: '채널',
      text21: '댓글 추가',
      text22: '아직 댓글이 없음'
    ),
    Config(
      name: 'Us, english',
      text1: 'setting, login',
      text2: 'welcome',
      text3: 'Choose wallpaper',
      text4: 'login',
      text5: 'Us.chan',
      text6: 'popular',
      text7: 'Real-time popular chapter',
      text8: 'language/channel change',
      text9: 'anacon',
      text10: 'best anacon',
      text11: 'make anacon',
      text12: 'explain this anacon',
      text13: 'error',
      text14: 'global best',
      text15: 'normal text',
      text16: 'best post',
      text17: 'recommend',
      text18: 'disrecommend',
      text19: 'chapters',
      text20: 'channel',
      text21: 'comment...'
      text22: 'No comment'
    ),
  ];

  String query = "";

  Future checklogin() async {
    final pref = await SharedPreferences.getInstance();
    bool? prefs = await pref.getBool('isLoggedIn');
    await pref.setBool('finishloading', true);

    if (prefs == true) {
      setState(() {
        isLoggedIn = true;
      });
    }
  }

  Future setmainchannel({required mainchannel}) async {
    final pref = await SharedPreferences.getInstance();
    pref.setString('mainchannel', mainchannel);
  }

  @override
  void initState() {
    super.initState();
    checklogin();
  }

  Widget build(BuildContext context) {
    final filter = config
        .where((e) => e.name.toLowerCase().contains(query.toLowerCase()))
        .toList();
    return Scaffold(
      backgroundColor: Colors.black,
      body: Padding(
        padding: EdgeInsets.all(40),
        child: Column(
          children: [
            Container(
              width: 100,
              height: 50,
              child: TextField(
                decoration: InputDecoration(
                  labelText: 'search',
                  icon: Icon(Icons.search),
                ),
                onChanged: (value) {
                  setState(() {
                    query = value;
                  });
                },
              ),
              decoration: BoxDecoration(border: Border.all()),
            ),
            Expanded(
              child: ListView.separated(
                itemBuilder: (context, index) {
                  final e = filter[index];
                  return Card(
                    child: ListTile(
                      title: Text(e.text5),
                      onTap: () {
                        Navigator.pushReplacement(
                          context,
                          MaterialPageRoute(
                            builder: (context) =>
                                Myapp(config: e, configs: config),
                          ),
                        );
                        setmainchannel(mainchannel: e);
                      },
                    ),
                  );
                },
                separatorBuilder: (context, index) => Divider(),
                itemCount: filter.length,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

//비동기 함수처리
class RequestQueue {   
  final Queue<Future<void> Function()> _queue = Queue();
  bool _isProcessing = false;

  Future<T> enqueue<T>(Future<T> Function() request) {
    final completer = Completer<T>();

    Future<void> wrapper() async {
      try {
        final result = await request();
        completer.complete(result);
      } catch (e, s) {
        completer.completeError(e, s);
      }
    }

    _queue.add(wrapper);

    if (!_isProcessing) _processNext();

    return completer.future;
  }

  void _processNext() async {
    if (_queue.isEmpty) {
      _isProcessing = false;
      return;
    }

    _isProcessing = true;

    final nextTask = _queue.removeFirst();
    await nextTask();

    _processNext();
  }
}

//앱 메인 화면
class Myapp extends StatefulWidget {
  final Config config;
  final List<Config> configs;

  Myapp({required this.config, required this.configs});
  State<Myapp> createState() => MyappState();
}

class MyappState extends State<Myapp> with TickerProviderStateMixin {
  late TabController _tabController;
  late TabController _tabControllertwo;
  late TextEditingController searchingController;
  late Future<List<dynamic>> _viewchapter;
  late Future<List<String>> _Favoritechapter;
  late Future<List<dynamic>> _bestchapter;
  late Future _Bestpost;
  late Future _Bestchapter;
  late Future _alreadyviewchapter;
  late Future _Fetchglobalbestpost;
  bool? loginstatues = false;
  bool _expand1 = false; // 운영관리 중인 챕터 펼치기
  String? username = 'anoy';
  String? _password;
  File? _backgroundimage;
  String query = '';
  String? _token;
  List<String>? _favoritechapter;
  String? _admirepassword;
  List<String>? _admirechapter;
  String? chapter_image;

  //데이터 불러오기
  Future loaddata() async {
    final pref = await SharedPreferences.getInstance();
    final prefs1 = await pref.getString('username') ?? 'anoy';
    final prefs2 = await pref.getString('password');
    final prefs3 = await pref.getBool('isLoggedIn') ?? false;
    final prefImage = await pref.getString('background_path'); //백그라운드 이미지
    final Token = await pref.getString('token');
    final finishloading = await pref.getBool('finishloading');
    final admire = await pref.getString('admire'); // 완장의 패스워드
    final admirechapter = await pref.getStringList(
      'admirechapter',
    ); // 완장으로 있는 챕터들 목록

    return setState(() {
      _admirechapter = admirechapter;
      _admirepassword = admire;
      loginstatues = prefs3;
      username = prefs1;
      _password = prefs2;
      _token = Token;
      if (prefImage != null && prefImage.isNotEmpty) {
        _backgroundimage = File(prefImage);
      } else {
        _backgroundimage = null; // 안전하게 초기화
      }
    });
  }

  //두번째 탭에 있는 글로벌 베스트
  Future fetchglobalbestpost() async {
    final apple = await http.get(
      Uri.parse('https://b91ca8088590.ngrok-free.app/globalbestpost'),
    );
    print('두번째 탭에 있는 글로벌 베스트는 어떤식으로 올까??');
    print(jsonDecode(apple.body));
    return jsonDecode(apple.body);
  }

  //즐겨찾기 챕터
  Future favoritechapter() async {
    final pref = await SharedPreferences.getInstance();
    final favorite = await pref.getStringList('favoritechapter');
    print(favorite);

    setState(() {
      _favoritechapter = favorite;
    });
  }

  Future setdata({required token}) async {
    final apple = await SharedPreferences.getInstance();
    await apple.setString('token', token);
    print('데이터 세팅 됨');
    print(token);
    fetchstatu();
  }

  //실시간 베스트 게시글 가져오기
  Future fetchbestpost() async {
    final apple = await http.post(
      Uri.parse('https://b91ca8088590.ngrok-free.app/bestpost'),
      headers: ({"content-type": "application/json"}),
      body: jsonEncode({"channel_name": widget.config.text5}),
    );
    final kiwi = jsonDecode(apple.body);
    return kiwi;
  }

  //실시간 베스트
  Widget bestpost() {
    return FutureBuilder(
      future: _Bestpost,
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return Center(child: CircularProgressIndicator());
        }
        if (snapshot.hasError) {
          return Center(child: Text(widget.config.text13));
        }
        if (snapshot.hasData) {
          final List<dynamic> data = snapshot.data['ok'];
          if (data.isEmpty) {
            return Center(child: Text('베스트글 없음'));
          }
          return ListView.separated(
            padding: EdgeInsets.zero,
            shrinkWrap: true,
            physics: NeverScrollableScrollPhysics(),
            itemBuilder: (context, index) {
              return InkWell(
                child: Row(
                  children: [
                    SizedBox(width: 10),
                    Icon(Icons.star),
                    Text(data[index]['title'], style: TextStyle(fontSize: 15)),
                  ],
                ),
              );
            },
            separatorBuilder: (context, index) => Divider(),
            itemCount: data.length,
          );
        } else {
          return Text('에러발생');
        }
      },
    );
  }

  //베스트 챕터가 어떤식으로 나타나는지
  // {ok: [{chapter_image: /chapterimage_folder\1000000314.jpg, cnt: 461, des: , id: 1, parent_channel: kor.chan, password: kk1020@@, recommendlimit: 5, rule: 없음, status: pending, title: 특이점이 온다, username: anoy}]}
  //베스트 챕터 가져오는 함수
  Future bestchapter() async {
    final apple = await http.get(
      Uri.parse('https://b91ca8088590.ngrok-free.app/bestchapter'),
    );
    return jsonDecode(apple.body)['ok'];
  }

  Future fetchstatu() async {
    final pref = await SharedPreferences.getInstance();
    final token = pref.getString('token');
    final password = pref.getString('password');
    await http.post(
      Uri.parse('https://b91ca8088590.ngrok-free.app/statu'),
      headers: ({"content-type": "application/json"}),
      body: jsonEncode({"token": token, "password": password}),
    );
  }

  //토큰 받아오는
  Future gettoken() async {
    await Future.delayed(Duration(seconds: 86400));
    final apple = await http.get(
      Uri.parse('https://b91ca8088590.ngrok-free.app/token'),
    );
    final data = jsonDecode(apple.body);
    final token = data['token'];
    setdata(token: token);
  }

  //챕터 가져오는 함수
  Future fetchChapter() async {
    final apple = await http.get(
      Uri.parse('https://b91ca8088590.ngrok-free.app/fetchchapter'),
    );
    return jsonDecode(apple.body);
  }

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 3, vsync: this);
    _tabControllertwo = TabController(length: 2, vsync: this);

    final rq = RequestQueue();

    _Bestchapter = rq.enqueue(() => bestchapter());
    _Bestpost = rq.enqueue(() => fetchbestpost());
    _Fetchglobalbestpost = rq.enqueue(() => fetchglobalbestpost());
    _alreadyviewchapter = rq.enqueue(() => fetchalreadyviewchapter());
  }

  final Queue<Future Function()> _requestQueue = Queue();
  bool _isProcessing = false;

  void enqueueRequest(Future Function() request) {
    _requestQueue.add(request);

    if (!_isProcessing) {
      _processNext();
    }
  }

  void _processNext() async {
    if (_requestQueue.isEmpty) {
      _isProcessing = false;
      return;
    }

    _isProcessing = true;

    final nextRequest = _requestQueue.removeFirst();

    try {
      await nextRequest();
    } catch (e) {
      print("요청 에러: $e");
    }

    _processNext(); // 다음 요청 실행
  }

  // 새로고침 함수
  Future<void> _refreshall() async {
    final result2 = await fetchalreadyviewchapter();
    final result3 = await favoritechapter();
    final result4 = await bestchapter();

    setState(() {
      _bestchapter = result4;
      _Favoritechapter = result3;
      _viewchapter = result2;
    });
  }

  //방문기록
  Future fetchalreadyviewchapter() async {
    final pref = await SharedPreferences.getInstance();
    final passowrd = pref.getString('password');
    final _token = pref.getString('token');
    final apple = await http.post(
      Uri.parse('https://b91ca8088590.ngrok-free.app/fetchviewchapter'),
      headers: ({"content-type": "application/json"}),
      body: jsonEncode({"token": _token, "password": passowrd}),
    );
    final kiwi = jsonDecode(apple.body);
    return kiwi['ok'];
  }

  //위젯함수
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color.fromARGB(255, 146, 154, 194),
      //설정탭
      drawer: Drawer(
        child: Column(
          children: [
            ListTile(
              title: Text(widget.config.text1),
              onTap: () => Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (context) => Settingpage(config: widget.config),
                ),
              ),
            ),
            UserAccountsDrawerHeader(
              accountName: loginstatues ?? false
                  ? Text("${widget.config.text2} $username")
                  : Text('___'),
              accountEmail: Text('_____'),
            ),
            Padding(
              padding: EdgeInsets.all(10),
              child: InkWell(
                child: Row(
                  children: [Text(widget.config.text8), Icon(Icons.language)],
                ),
                onTap: () => Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => loadingpage()),
                ),
              ),
            ),
            Padding(
              padding: EdgeInsets.all(10),
              child: InkWell(
                child: Row(
                  children: [Text(widget.config.text9), Icon(Icons.circle)],
                ),
                onTap: () => Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (context) => Anacon(config: widget.config),
                  ),
                ),
              ),
            ),
            GestureDetector(
              onTap: () {
                setState(() {
                  _expand1 = !_expand1;
                });
              },
              child: Padding(
                padding: EdgeInsets.all(10),
                child: Row(
                  children: [
                    Text('관리중인 챕터 보기'),
                    Icon(  
                      _expand1 ? Icons.arrow_drop_down : Icons.arrow_drop_up,
                    ),
                  ],
                ),
              ),
            ),
            if (_expand1 == true)
              Expanded(
                child: ListView.separated(
                  padding: EdgeInsets.zero,
                  itemBuilder: (context, index) {
                    return ListTile(title: Text(_admirechapter![index]));
                  },
                  separatorBuilder: (context, index) => Divider(),
                  itemCount: _admirechapter!.length,
                ),
              ),
          ],
        ),
      ),
      //--------------------------------------
      body: RefreshIndicator(
        onRefresh: _refreshall,
        child: CustomScrollView(
          slivers: [
            SliverAppBar(
              title: Text('anacave'),
              backgroundColor: Colors.grey,
              actions: [
                IconButton(
                  onPressed: () => Navigator.push(
                    context,
                    MaterialPageRoute(
                      builder: (context) =>
                          Searchpage(config: widget.config, anacon: true),
                    ),
                  ),
                  icon: Icon(Icons.search),
                ),
              ],
            ),
            //첫번째 탭
            SliverToBoxAdapter(
              child: SizedBox(
                height: MediaQuery.of(context).size.height,
                child: Stack(
                  children: [
                    Container(
                      width: double.infinity,
                      height: double.infinity,
                      decoration: BoxDecoration(
                        image:
                            (_backgroundimage != null &&
                                _backgroundimage!.path.isNotEmpty)
                            ? DecorationImage(
                                image: FileImage(_backgroundimage!),
                                fit: BoxFit.cover,
                              )
                            : null,
                      ),
                    ),
                    SizedBox(
                      height: MediaQuery.of(context).size.height,
                      child: TabBarView(
                        controller: _tabController,
                        children: [
                          TabBarView(
                            controller: _tabControllertwo, //첫번째 탭안에 두개의 탭을 만듦
                            children: [
                              DefaultTabController(
                                length: 2,
                                child: Column(
                                  children: [
                                    TabBar(
                                      labelColor: Colors.black,
                                      tabs: [
                                        Tab(text: widget.config.text6),
                                        Tab(text: "즐겨찾기"),
                                      ],
                                    ),
                                    Expanded(
                                      child: TabBarView(
                                        children: [
                                          //______________첫번째 탭1
                                          Padding(
                                            padding: EdgeInsets.all(20),
                                            child: Column(
                                              crossAxisAlignment:
                                                  CrossAxisAlignment.start,
                                              children: [
                                                Row(
                                                  children: [
                                                    Text(
                                                      widget.config.text6,
                                                      style: TextStyle(
                                                        fontWeight:
                                                            FontWeight.bold,
                                                      ),
                                                    ),
                                                    Expanded(
                                                      child: Text(
                                                        widget.config.text5,
                                                        style: TextStyle(
                                                          fontWeight:
                                                              FontWeight.w200,
                                                        ),
                                                      ),
                                                    ),
                                                  ],
                                                ),
                                                //실시간 베스트글
                                                Divider(),
                                                Container(
                                                  width: double.infinity,
                                                  height: 300,
                                                  decoration: BoxDecoration(
                                                    border: Border.all(),
                                                  ),
                                                  child: bestpost(),
                                                ),
                                                Divider(),
                                                Text(
                                                  widget.config.text7,
                                                  style: TextStyle(
                                                    fontWeight: FontWeight.bold,
                                                  ),
                                                ),
                                                //실시간 인기있는 챕터
                                                Divider(),
                                                Container(
                                                  width: double.infinity,
                                                  height: 200,
                                                  decoration: BoxDecoration(
                                                    border: Border.all(),
                                                  ),
                                                  child: FutureBuilder(
                                                    future: _Bestchapter,
                                                    builder: (context, snapshot) {
                                                      if (snapshot
                                                              .connectionState ==
                                                          ConnectionState
                                                              .waiting)
                                                        ;
                                                      if (snapshot.hasError) {
                                                        return Text('에러 발생');
                                                      }
                                                      if (snapshot.hasData) {
                                                        final List<dynamic>
                                                        data = snapshot.data;

                                                        print(
                                                          '인기있는 챕터는 과연 데이터로 왔을까??',
                                                        );
                                                        print(data);

                                                        if (data.isEmpty) {
                                                          return Text(
                                                            '아직 인기있는 챕터가 없음',
                                                          );
                                                        }
                                                        return ListView.separated(
                                                          padding:
                                                              EdgeInsets.all(
                                                                10,
                                                              ),
                                                          physics:
                                                              NeverScrollableScrollPhysics(),
                                                          itemBuilder: (context, index) {
                                                            final String?
                                                            image =
                                                                data[index]['chapter_image'];

                                                            return InkWell(
                                                              child: Row(
                                                                children: [
                                                                  CircleAvatar(
                                                                    backgroundImage:
                                                                        (image !=
                                                                                null &&
                                                                            image.isNotEmpty)
                                                                        ? NetworkImage(
                                                                            "https://c0f681083848.ngrok-free.app//${image.replaceAll("\\", "/")}",
                                                                          )
                                                                        : null,

                                                                    child:
                                                                        (image ==
                                                                                null ||
                                                                            image.isEmpty)
                                                                        ? Icon(
                                                                            Icons.image_not_supported,
                                                                          )
                                                                        : null,
                                                                  ),
                                                                  SizedBox(
                                                                    width: 4,
                                                                  ),
                                                                  Text(
                                                                    data[index]['title'],
                                                                  ),
                                                                ],
                                                              ),
                                                              onTap: () {
                                                                setState(() {
                                                                  chapter_image =
                                                                      data[index]['chapter_image'];
                                                                  fetchalreadyviewchapter();
                                                                });
                                                                Navigator.push(
                                                                  context,
                                                                  MaterialPageRoute(
                                                                    builder: (context) => Chapterpage(
                                                                      title:
                                                                          data[index]['title'],
                                                                      parent_channel:
                                                                          data[index]['parent_channel'],
                                                                      config: widget
                                                                          .config,
                                                                      admirepassword:
                                                                          null,
                                                                      admireusername:
                                                                          null,
                                                                      chapter_image:
                                                                          data[index]['chapter_image'],
                                                                    ),
                                                                  ),
                                                                );
                                                              },
                                                            );
                                                          },
                                                          separatorBuilder:
                                                              (
                                                                context,
                                                                index,
                                                              ) => Divider(),
                                                          itemCount:
                                                              data.length,
                                                        );
                                                      } else {
                                                        return Text('에러 발생');
                                                      }
                                                    },
                                                  ),
                                                ),
                                              ],
                                            ),
                                          ),
                                          //첫번째 탭2__________________
                                          Padding(
                                            padding: EdgeInsets.all(20),
                                            child: Column(
                                              crossAxisAlignment:
                                                  CrossAxisAlignment.start,
                                              children: [
                                                Text(
                                                  "최근 방문",
                                                  style: TextStyle(
                                                    fontWeight: FontWeight.bold,
                                                  ),
                                                ),
                                                Divider(),
                                                Container(
                                                  width: double.infinity,
                                                  height: 200,
                                                  decoration: BoxDecoration(
                                                    border: Border.all(),
                                                  ),
                                                  child: FutureBuilder(
                                                    future: _alreadyviewchapter,
                                                    builder: (context, snapshot) {
                                                      // 1) 대기중
                                                      if (snapshot
                                                              .connectionState ==
                                                          ConnectionState
                                                              .waiting) {
                                                        return Center(
                                                          child:
                                                              CircularProgressIndicator(),
                                                        );
                                                      }

                                                      // 2) 에러
                                                      if (snapshot.hasError) {
                                                        return Center(
                                                          child: Text(
                                                            widget
                                                                .config
                                                                .text13,
                                                          ),
                                                        );
                                                      }

                                                      // 3) 데이터 없음
                                                      if (!snapshot.hasData ||
                                                          snapshot.data ==
                                                              null) {
                                                        return Center(
                                                          child: Text(
                                                            "방문기록이 없습니다.",
                                                          ),
                                                        );
                                                      }

                                                      // 4) 데이터 타입 체크
                                                      final raw = snapshot.data;
                                                      if (raw is! List) {
                                                        return Center(
                                                          child: Text(
                                                            "데이터 형식 오류",
                                                          ),
                                                        );
                                                      }

                                                      final List<dynamic> data =
                                                          raw;

                                                      if (data.isEmpty) {
                                                        return Center(
                                                          child: Text(
                                                            "방문기록이 없습니다.",
                                                          ),
                                                        );
                                                      }

                                                      // ---- 필터링 시작 ----

                                                      // password가 null인 방문기록
                                                      final List<dynamic>
                                                      noPasswordList = data.where((
                                                        e,
                                                      ) {
                                                        try {
                                                          return e['password'] ==
                                                              null;
                                                        } catch (_) {
                                                          return false;
                                                        }
                                                      }).toList();

                                                      // password가 있는 방문기록
                                                      final List<dynamic>
                                                      withPasswordList = data
                                                          .where((e) {
                                                            try {
                                                              return e['password'] !=
                                                                  null;
                                                            } catch (_) {
                                                              return false;
                                                            }
                                                          })
                                                          .toList();

                                                      // token 기반 방문기록
                                                      final List<dynamic>
                                                      tokenFilter =
                                                          noPasswordList.where((
                                                            e,
                                                          ) {
                                                            try {
                                                              return e['token'] ==
                                                                  _token;
                                                            } catch (_) {
                                                              return false;
                                                            }
                                                          }).toList();

                                                      // password 기반 방문기록
                                                      final List<dynamic>
                                                      passwordFilter =
                                                          withPasswordList.where((
                                                            e,
                                                          ) {
                                                            try {
                                                              return e['password'] ==
                                                                  _password;
                                                            } catch (_) {
                                                              return false;
                                                            }
                                                          }).toList();

                                                      // ---- 필터링 끝 ----

                                                      //토큰이 있을때
                                                      if (_password == null) {
                                                        if (tokenFilter
                                                            .isEmpty) {
                                                          return Center(
                                                            child: Text(
                                                              "방문기록이 없습니다.",
                                                            ),
                                                          );
                                                        }

                                                        return ListView.separated(
                                                          physics:
                                                              NeverScrollableScrollPhysics(),
                                                          shrinkWrap: true,
                                                          itemCount: tokenFilter
                                                              .length,
                                                          separatorBuilder:
                                                              (_, __) =>
                                                                  Divider(),
                                                          itemBuilder: (context, index) {
                                                            final item =
                                                                tokenFilter[index];

                                                            return InkWell(
                                                              onTap: () {
                                                                Navigator.push(
                                                                  context,
                                                                  MaterialPageRoute(
                                                                    builder: (context) => Chapterpage(
                                                                      title:
                                                                          item['alreadyviewchapter'],
                                                                      parent_channel: widget
                                                                          .config
                                                                          .text5,
                                                                      config: widget
                                                                          .config,
                                                                      admirepassword:
                                                                          null,
                                                                      admireusername:
                                                                          null,
                                                                      chapter_image:
                                                                          null,
                                                                    ),
                                                                  ),
                                                                );
                                                              },
                                                              child: Padding(
                                                                padding:
                                                                    EdgeInsets.only(
                                                                      left: 10,
                                                                    ),
                                                                child: Row(
                                                                  children: [
                                                                    SizedBox(
                                                                      width: 5,
                                                                    ),
                                                                    Expanded(
                                                                      child: Text(
                                                                        "${item['alreadyviewchapter'] ?? ""}",
                                                                      ),
                                                                    ),
                                                                  ],
                                                                ),
                                                              ),
                                                            );
                                                          },
                                                        );
                                                      }

                                                      //패스워드 있을때
                                                      if (_password != null &&
                                                          passwordFilter
                                                              .isNotEmpty) {
                                                        return ListView.separated(
                                                          physics:
                                                              NeverScrollableScrollPhysics(),
                                                          shrinkWrap: true,
                                                          itemCount:
                                                              passwordFilter
                                                                  .length,
                                                          separatorBuilder:
                                                              (_, __) =>
                                                                  Divider(),
                                                          itemBuilder: (context, index) {
                                                            final item =
                                                                passwordFilter[index];

                                                            return InkWell(
                                                              onTap: () {
                                                                Navigator.push(
                                                                  context,
                                                                  MaterialPageRoute(
                                                                    builder: (context) => Chapterpage(
                                                                      title:
                                                                          item['title'],
                                                                      parent_channel: widget
                                                                          .config
                                                                          .text5,
                                                                      config: widget
                                                                          .config,
                                                                      admirepassword:
                                                                          null,
                                                                      admireusername:
                                                                          null,
                                                                      chapter_image:
                                                                          item['chapter_image'],
                                                                    ),
                                                                  ),
                                                                );
                                                              },
                                                              child: Row(
                                                                children: [
                                                                  SizedBox(
                                                                    width: 5,
                                                                  ),
                                                                  Expanded(
                                                                    child: Text(
                                                                      "${item['alreadyviewchapter'] ?? item['title'] ?? ""}",
                                                                      style: TextStyle(
                                                                        fontSize:
                                                                            25,
                                                                      ),
                                                                    ),
                                                                  ),
                                                                ],
                                                              ),
                                                            );
                                                          },
                                                        );
                                                      }

                                                      // 7) 모든 조건 실패 = 방문기록 없음
                                                      return Center(
                                                        child: Text(
                                                          "방문기록이 없습니다.",
                                                        ),
                                                      );
                                                    },
                                                  ),
                                                ),

                                                SizedBox(height: 20),
                                                Text(
                                                  '즐겨찾기',
                                                  style: TextStyle(
                                                    fontWeight: FontWeight.w800,
                                                  ),
                                                ),
                                                Divider(),
                                                Padding(
                                                  padding: EdgeInsets.all(5),

                                                  child: ListView.separated(
                                                    padding: EdgeInsets.zero,
                                                    physics:
                                                        NeverScrollableScrollPhysics(),
                                                    shrinkWrap: true,

                                                    itemBuilder: (context, index) {
                                                      return (_favoritechapter !=
                                                              null)
                                                          ? InkWell(
                                                              child: Row(
                                                                children: [
                                                                  Icon(
                                                                    Icons.star,
                                                                  ),
                                                                  SizedBox(
                                                                    width: 5,
                                                                  ),
                                                                  Text(
                                                                    _favoritechapter![index],
                                                                  ),
                                                                ],
                                                              ),
                                                              onTap: () => Navigator.push(
                                                                context,
                                                                MaterialPageRoute(
                                                                  builder: (context) => Chapterpage(
                                                                    title:
                                                                        _favoritechapter![index],
                                                                    parent_channel:
                                                                        widget
                                                                            .config
                                                                            .text5,
                                                                    config: widget
                                                                        .config,
                                                                    admirepassword:
                                                                        null,
                                                                    admireusername:
                                                                        null,
                                                                    chapter_image:
                                                                        null,
                                                                  ),
                                                                ),
                                                              ),
                                                            )
                                                          : Text(
                                                              '아직 즐겨찾기한 항목이 없음',
                                                            );
                                                    },
                                                    separatorBuilder:
                                                        (context, index) =>
                                                            Divider(),
                                                    itemCount:
                                                        _favoritechapter
                                                            ?.length ??
                                                        0,
                                                  ),
                                                ),
                                              ],
                                            ),
                                          ),
                                        ],
                                      ),
                                    ),
                                  ],
                                ),
                              ),
                            ],
                          ),
                          // 두번째 탭 -------------------------------------------------------------------
                          SingleChildScrollView(
                            child: SafeArea(
                              child: Padding(
                                padding: EdgeInsets.all(10),
                                child: Column(
                                  crossAxisAlignment: CrossAxisAlignment.start,
                                  children: [
                                    Text(
                                      widget.config.text20,
                                      style: TextStyle(
                                        fontWeight: FontWeight.w500,
                                      ),
                                    ),
                                    Divider(),
                                    Container(
                                      width: 400,
                                      height: 300,
                                      child: ListView.separated(
                                        physics: NeverScrollableScrollPhysics(),
                                        shrinkWrap: true,
                                        itemBuilder: (context, index) {
                                          final e = widget.configs[index];
                                          return ListTile(
                                            title: Text(e.text5),
                                            onTap: () => Navigator.push(
                                              context,
                                              MaterialPageRoute(
                                                builder: (context) =>
                                                    Channelpage(
                                                      config: e,
                                                      userconfig: widget.config,
                                                    ),
                                              ),
                                            ),
                                          );
                                        },
                                        separatorBuilder: (context, index) =>
                                            Divider(),
                                        itemCount: widget.configs.length,
                                      ),
                                    ),
                                    Text(widget.config.text14), //... 글로벌 베스트
                                    Divider(),
                                    Padding(
                                      padding: EdgeInsets.all(5),
                                      child: FutureBuilder(
                                        future: _Fetchglobalbestpost,
                                        builder: (context, snapshot) {
                                          if (snapshot.connectionState ==
                                              ConnectionState.waiting) {
                                            return CircularProgressIndicator();
                                          }
                                          if (snapshot.hasError) {
                                            return Text(widget.config.text13);
                                          }
                                          if (snapshot.hasData) {
                                            final List<dynamic> data =
                                                snapshot.data['ok'];
                                            return ListView.separated(
                                              padding: EdgeInsets.zero,
                                              shrinkWrap: true,
                                              physics:
                                                  NeverScrollableScrollPhysics(),
                                              separatorBuilder:
                                                  (context, index) => Divider(),
                                              itemCount: data.length,
                                              itemBuilder: (context, index) {
                                                return InkWell(
                                                  child: Row(
                                                    children: [
                                                      Text(
                                                        data[index]['title'],
                                                        style: TextStyle(
                                                          fontWeight:
                                                              FontWeight.bold,
                                                        ),
                                                      ),
                                                      Expanded(
                                                        child: Text(
                                                          data[index]['chapter_name'],
                                                          style: TextStyle(
                                                            fontWeight:
                                                                FontWeight.w100,
                                                          ),
                                                        ),
                                                      ),
                                                    ],
                                                  ),
                                                  onTap: () => Navigator.push(
                                                    context,
                                                    MaterialPageRoute(
                                                      builder: (context) => Bestpost(
                                                        title:
                                                            data[index]['title'],
                                                        content:
                                                            data[index]['content'],
                                                        token:
                                                            data[index]['token'],
                                                        config: widget.config,
                                                        chapter_name:
                                                            data[index]['chapter_name'],
                                                        parent_channel:
                                                            data[index]['parent_channel'],
                                                      ),
                                                    ),
                                                  ),
                                                );
                                              },
                                            );
                                          } else {
                                            return Center(
                                              child: Text(widget.config.text13),
                                            );
                                          }
                                        },
                                      ),
                                    ),
                                  ],
                                ),
                              ),
                            ),
                          ),
                          // 세번째 탭------------------------------------------
                          Container(
                            decoration: BoxDecoration(),
                            child: Padding(
                              padding: EdgeInsets.all(20),
                              child: Text(widget.config.text13),
                            ),
                          ),
                        ],
                      ),
                    ),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
      // 바텀
      bottomNavigationBar: Material(
        child: SizedBox(
          height: 40,
          child: Expanded(
            child: TabBar(
              controller: _tabController,
              labelColor: const Color.fromARGB(255, 10, 10, 10),
              indicatorWeight: 3,
              tabs: [
                Tab(icon: Icon(Icons.home, color: Colors.black)),
                Tab(icon: Icon(Icons.language, color: Colors.black)),
                Tab(icon: Icon(Icons.notifications, color: Colors.black)),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
