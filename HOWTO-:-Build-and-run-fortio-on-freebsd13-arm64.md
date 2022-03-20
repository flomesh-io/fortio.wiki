A quick note on how to run fortio on freebsd13-arm64. I use UTM run freebsd13 VM on my MacBook Pro M1 . 

1. Install go : pkg install go
2. Check go version. Fortio requires go version higher than 1.16. Default go version on freebsd13 is 1.17.x : go version 
3. Optional set goproxy : setenv GOPROXY https://goproxy.cn
4. Clone fortio code : git clone https://github.com/fortio/fortio.git
5. Build fortio : cd fortio ; make install
6. Verify installation : fortio --verison

Put it all together : 

~~~~csh
pkg install go
go version
setenv GOPROXY https://goproxy.cn
git clone https://github.com/fortio/fortio.git
cd fortio
make install
which fortio
fortio --version
~~~~  

Result will like this: 
~~~~csh
root@freebsd13-aa64:~/fortio # go version
go version go1.17.5 freebsd/arm64
root@freebsd13-aa64:~/fortio # which fortio
/usr/bin/fortio
root@freebsd13-aa64:~/fortio # fortio --version
dev unknown go1.17.5
root@freebsd13-aa64:~/fortio # 
~~~~

Try CLI load test with pipy:

Build pipy reference this doc : https://github.com/flomesh-io/pipy/wiki/HOWTO-:-how-to-build-pipy-on-freebsd13
~~~~csh
# Run pipy basic echo service 
cd ~/pipy
bin/pipy tutorial/01-hello/hello.js
# Run CLI load test like this : 
fortio load -c 100 -n 1000000 -qps 0 http://127.0.0.1:8080/
~~~~

My local result like this : 
~~~~csh
root@freebsd13-aa64:~ # fortio load -c 100 -n 1000000 -qps 0 http://127.0.0.1:8080/
Fortio dev running at 0 queries per second, 4->4 procs, for 1000000 calls: http://127.0.0.1:8080/
10:23:40 I httprunner.go:87> Starting http test for http://127.0.0.1:8080/ with 100 threads at -1.0 qps and parallel warmup
Starting at max qps with 100 thread(s) [gomax 4] for exactly 1000000 calls (10000 per thread + 0)
10:23:43 I periodic.go:693> T070 ended after 3.635909542s : 10000 calls. qps=2750.3434517513633
10:23:43 I periodic.go:693> T058 ended after 3.637011292s : 10000 calls. qps=2749.510297643585
10:23:43 I periodic.go:693> T068 ended after 3.637764084s : 10000 calls. qps=2748.9413191974327
10:23:43 I periodic.go:693> T036 ended after 3.638211s : 10000 calls. qps=2748.603640635466
10:23:43 I periodic.go:693> T025 ended after 3.638569625s : 10000 calls. qps=2748.3327325363466
10:23:43 I periodic.go:693> T017 ended after 3.640721792s : 10000 calls. qps=2746.708090130277
10:23:43 I periodic.go:693> T008 ended after 3.640959876s : 10000 calls. qps=2746.5284816558083
10:23:43 I periodic.go:693> T015 ended after 3.641161625s : 10000 calls. qps=2746.3763023702636
10:23:43 I periodic.go:693> T034 ended after 3.64166275s : 10000 calls. qps=2745.9983767030594
10:23:43 I periodic.go:693> T014 ended after 3.642061209s : 10000 calls. qps=2745.697951283388
10:23:43 I periodic.go:693> T001 ended after 3.64228975s : 10000 calls. qps=2745.525668296983
10:23:43 I periodic.go:693> T073 ended after 3.64260375s : 10000 calls. qps=2745.2889982886554
10:23:43 I periodic.go:693> T071 ended after 3.642691292s : 10000 calls. qps=2745.223022868225
10:23:43 I periodic.go:693> T031 ended after 3.642749125s : 10000 calls. qps=2745.1794391687627
10:23:43 I periodic.go:693> T023 ended after 3.642902251s : 10000 calls. qps=2745.0640481102496
10:23:43 I periodic.go:693> T032 ended after 3.642968459s : 10000 calls. qps=2745.0141587953835
10:23:43 I periodic.go:693> T033 ended after 3.642950459s : 10000 calls. qps=2745.0277220473176
10:23:43 I periodic.go:693> T035 ended after 3.64297725s : 10000 calls. qps=2745.0075347025568
10:23:43 I periodic.go:693> T021 ended after 3.643356167s : 10000 calls. qps=2744.7220479226894
10:23:43 I periodic.go:693> T076 ended after 3.643498792s : 10000 calls. qps=2744.614605597487
10:23:43 I periodic.go:693> T027 ended after 3.644229917s : 10000 calls. qps=2744.0639662582516
10:23:43 I periodic.go:693> T026 ended after 3.644429709s : 10000 calls. qps=2743.913533386247
10:23:43 I periodic.go:693> T012 ended after 3.644785459s : 10000 calls. qps=2743.6457131673383
10:23:43 I periodic.go:693> T010 ended after 3.644826792s : 10000 calls. qps=2743.61459972499
10:23:43 I periodic.go:693> T007 ended after 3.645244417s : 10000 calls. qps=2743.3002718182343
10:23:43 I periodic.go:693> T011 ended after 3.645312626s : 10000 calls. qps=2743.2489407562816
10:23:43 I periodic.go:693> T059 ended after 3.645767334s : 10000 calls. qps=2742.9067968054815
10:23:43 I periodic.go:693> T074 ended after 3.646154542s : 10000 calls. qps=2742.6155103438837
10:23:43 I periodic.go:693> T046 ended after 3.6462565s : 10000 calls. qps=2742.538820294184
10:23:43 I periodic.go:693> T019 ended after 3.646269584s : 10000 calls. qps=2742.528979173801
10:23:43 I periodic.go:693> T013 ended after 3.646687792s : 10000 calls. qps=2742.2144615554193
10:23:43 I periodic.go:693> T060 ended after 3.646705625s : 10000 calls. qps=2742.201051668381
10:23:43 I periodic.go:693> T029 ended after 3.6468875s : 10000 calls. qps=2742.0642945525465
10:23:43 I periodic.go:693> T009 ended after 3.646938376s : 10000 calls. qps=2742.0260418461207
10:23:43 I periodic.go:693> T016 ended after 3.64719025s : 10000 calls. qps=2741.836678248413
10:23:43 I periodic.go:693> T069 ended after 3.647650959s : 10000 calls. qps=2741.4903762451795
10:23:43 I periodic.go:693> T077 ended after 3.647766709s : 10000 calls. qps=2741.4033839739177
10:23:43 I periodic.go:693> T078 ended after 3.64778675s : 10000 calls. qps=2741.3883226589383
10:23:43 I periodic.go:693> T024 ended after 3.647774042s : 10000 calls. qps=2741.3978730209956
10:23:43 I periodic.go:693> T020 ended after 3.648187209s : 10000 calls. qps=2741.0874023488195
10:23:43 I periodic.go:693> T044 ended after 3.64834075s : 10000 calls. qps=2740.972043250072
10:23:43 I periodic.go:693> T064 ended after 3.648670334s : 10000 calls. qps=2740.7244515393368
10:23:43 I periodic.go:693> T000 ended after 3.648674292s : 10000 calls. qps=2740.721478462951
10:23:43 I periodic.go:693> T056 ended after 3.648697417s : 10000 calls. qps=2740.704108103903
10:23:43 I periodic.go:693> T022 ended after 3.648922917s : 10000 calls. qps=2740.5347351710034
10:23:43 I periodic.go:693> T061 ended after 3.649039334s : 10000 calls. qps=2740.447302616004
10:23:43 I periodic.go:693> T049 ended after 3.649044875s : 10000 calls. qps=2740.443141302832
10:23:43 I periodic.go:693> T041 ended after 3.649063042s : 10000 calls. qps=2740.4294979017795
10:23:43 I periodic.go:693> T030 ended after 3.649175334s : 10000 calls. qps=2740.345169723215
10:23:43 I periodic.go:693> T040 ended after 3.64937225s : 10000 calls. qps=2740.197303796564
10:23:43 I periodic.go:693> T099 ended after 3.649670459s : 10000 calls. qps=2739.9734064592703
10:23:43 I periodic.go:693> T018 ended after 3.649691625s : 10000 calls. qps=2739.957516273721
10:23:43 I periodic.go:693> T075 ended after 3.649781625s : 10000 calls. qps=2739.88995163512
10:23:43 I periodic.go:693> T043 ended after 3.649805375s : 10000 calls. qps=2739.8721226333882
10:23:43 I periodic.go:693> T002 ended after 3.650291834s : 10000 calls. qps=2739.506991429223
10:23:43 I periodic.go:693> T072 ended after 3.650620167s : 10000 calls. qps=2739.2606030053744
10:23:43 I periodic.go:693> T048 ended after 3.65064525s : 10000 calls. qps=2739.2417819836096
10:23:43 I periodic.go:693> T003 ended after 3.650652167s : 10000 calls. qps=2739.236591860163
10:23:43 I periodic.go:693> T039 ended after 3.650657542s : 10000 calls. qps=2739.2325587794066
10:23:43 I periodic.go:693> T037 ended after 3.650830209s : 10000 calls. qps=2739.103006036291
10:23:43 I periodic.go:693> T028 ended after 3.651269375s : 10000 calls. qps=2738.773553238591
10:23:43 I periodic.go:693> T038 ended after 3.651662667s : 10000 calls. qps=2738.4785813787767
10:23:43 I periodic.go:693> T053 ended after 3.651776s : 10000 calls. qps=2738.3935925971364
10:23:43 I periodic.go:693> T055 ended after 3.651780001s : 10000 calls. qps=2738.390592330756
10:23:43 I periodic.go:693> T050 ended after 3.651920459s : 10000 calls. qps=2738.2852699749888
10:23:44 I periodic.go:693> T081 ended after 3.652344375s : 10000 calls. qps=2737.967445909314
10:23:44 I periodic.go:693> T047 ended after 3.652362709s : 10000 calls. qps=2737.9537019580275
10:23:44 I periodic.go:693> T080 ended after 3.652818375s : 10000 calls. qps=2737.6121595424247
10:23:44 I periodic.go:693> T005 ended after 3.653180334s : 10000 calls. qps=2737.340915511454
10:23:44 I periodic.go:693> T045 ended after 3.653299376s : 10000 calls. qps=2737.2517198272994
10:23:44 I periodic.go:693> T006 ended after 3.653490667s : 10000 calls. qps=2737.108401651215
10:23:44 I periodic.go:693> T062 ended after 3.6536995s : 10000 calls. qps=2736.9519578717404
10:23:44 I periodic.go:693> T079 ended after 3.653774209s : 10000 calls. qps=2736.8959952062546
10:23:44 I periodic.go:693> T085 ended after 3.653780209s : 10000 calls. qps=2736.891500853822
10:23:44 I periodic.go:693> T094 ended after 3.653941209s : 10000 calls. qps=2736.7709079087153
10:23:44 I periodic.go:693> T051 ended after 3.65397475s : 10000 calls. qps=2736.7457862154083
10:23:44 I periodic.go:693> T004 ended after 3.653978625s : 10000 calls. qps=2736.7428839297054
10:23:44 I periodic.go:693> T054 ended after 3.653987584s : 10000 calls. qps=2736.7361738687287
10:23:44 I periodic.go:693> T093 ended after 3.654465s : 10000 calls. qps=2736.3786491319524
10:23:44 I periodic.go:693> T089 ended after 3.654475876s : 10000 calls. qps=2736.3705054595903
10:23:44 I periodic.go:693> T066 ended after 3.654547834s : 10000 calls. qps=2736.3166263594185
10:23:44 I periodic.go:693> T063 ended after 3.6545635s : 10000 calls. qps=2736.304896603931
10:23:44 I periodic.go:693> T091 ended after 3.654575125s : 10000 calls. qps=2736.2961925704017
10:23:44 I periodic.go:693> T065 ended after 3.654825501s : 10000 calls. qps=2736.1087409683146
10:23:44 I periodic.go:693> T087 ended after 3.654797542s : 10000 calls. qps=2736.1296720495607
10:23:44 I periodic.go:693> T042 ended after 3.655010959s : 10000 calls. qps=2735.9699087567083
10:23:44 I periodic.go:693> T082 ended after 3.655544209s : 10000 calls. qps=2735.570801025977
10:23:44 I periodic.go:693> T096 ended after 3.655839417s : 10000 calls. qps=2735.3499044567034
10:23:44 I periodic.go:693> T084 ended after 3.655969584s : 10000 calls. qps=2735.252515164251
10:23:44 I periodic.go:693> T095 ended after 3.656006584s : 10000 calls. qps=2735.224833501011
10:23:44 I periodic.go:693> T092 ended after 3.656206334s : 10000 calls. qps=2735.075399604075
10:23:44 I periodic.go:693> T057 ended after 3.656210167s : 10000 calls. qps=2735.0725322787493
10:23:44 I periodic.go:693> T052 ended after 3.65637975s : 10000 calls. qps=2734.9456795345177
10:23:44 I periodic.go:693> T086 ended after 3.656675375s : 10000 calls. qps=2734.7245720438063
10:23:44 I periodic.go:693> T083 ended after 3.656680667s : 10000 calls. qps=2734.720614311712
10:23:44 I periodic.go:693> T090 ended after 3.656781334s : 10000 calls. qps=2734.645330586781
10:23:44 I periodic.go:693> T098 ended after 3.657042292s : 10000 calls. qps=2734.4501926804624
10:23:44 I periodic.go:693> T067 ended after 3.657122042s : 10000 calls. qps=2734.390563168414
10:23:44 I periodic.go:693> T097 ended after 3.657355917s : 10000 calls. qps=2734.2157085446165
10:23:44 I periodic.go:693> T088 ended after 3.657363501s : 10000 calls. qps=2734.2100388068593
Ended after 3.657380042s : 1000000 calls. qps=2.7342e+05
Aggregated Function Time : count 1000000 avg 0.00036474629 +/- 0.0001004 min 1.625e-05 max 0.01317525 sum 364.746289
# range, mid point, percentile, count
>= 1.625e-05 <= 0.001 , 0.000508125 , 99.99, 999864
> 0.001 <= 0.002 , 0.0015 , 99.99, 85
> 0.002 <= 0.003 , 0.0025 , 100.00, 7
> 0.003 <= 0.004 , 0.0035 , 100.00, 5
> 0.004 <= 0.005 , 0.0045 , 100.00, 5
> 0.005 <= 0.006 , 0.0055 , 100.00, 5
> 0.006 <= 0.007 , 0.0065 , 100.00, 4
> 0.007 <= 0.008 , 0.0075 , 100.00, 4
> 0.008 <= 0.009 , 0.0085 , 100.00, 4
> 0.009 <= 0.01 , 0.0095 , 100.00, 4
> 0.01 <= 0.011 , 0.0105 , 100.00, 5
> 0.011 <= 0.012 , 0.0115 , 100.00, 3
> 0.012 <= 0.0131752 , 0.0125876 , 100.00, 5
# target 50% 0.000508191
# target 75% 0.000754163
# target 90% 0.000901745
# target 99% 0.000990295
# target 99.9% 0.00099915
Sockets used: 100 (for perfect keepalive, would be 100)
Jitter: false
Uniform: false
Code 200 : 1000000 (100.0 %)
Response Header Sizes : count 1000000 avg 63 +/- 0 min 63 max 63 sum 63000000
Response Body/Total Sizes : count 1000000 avg 74 +/- 0 min 74 max 74 sum 74000000
All done 1000000 calls (plus 0 warmup) 0.365 ms avg, 273419.8 qps
~~~~

Run fortio server and try GUI:
~~~csh
root@freebsd13-aa64:~ # fortio server
Fortio dev tcp-echo TCP server listening on [::]:8078
Fortio dev udp-echo UDP server listening on [::]:8078
Fortio dev grpc 'ping' TCP server listening on [::]:8079
Fortio dev https redirector TCP server listening on [::]:8081
Fortio dev echo TCP server listening on [::]:8080
Data directory is /root
UI started - visit:
http://localhost:8080/fortio/
(or any host/ip reachable on this server)
10:25:54 I fortio_main.go:282> Note: not using dynamic flag watching (use -config to set watch directory)
10:25:54 I fortio_main.go:290> All fortio dev unknown go1.17.5 servers started!
~~~~

Access web GUI in browser: http://192.168.31.136:8080/

Enjoy it~

