A quick note on how to run fortio on ubuntu21-arm64. I use UTM run ubuntu21 VM on my MacBook Pro M1 . 

1. Install go : apt install go
2. Check go version. Fortio requires go version higher than 1.16. Default go version on freebsd13 is 1.17.x : go version 
3. Optional set goproxy : export GOPROXY=https://goproxy.cn
4. Clone fortio code : git clone https://github.com/fortio/fortio.git
5. Build fortio : cd fortio ; make install
6. Verify installation : fortio --verison

Put it all together (as root) : 

~~~~csh
apt install go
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
caishu@ubuntu21-arm64:~$ go version
go version go1.17 linux/arm64
caishu@ubuntu21-arm64:~$ which fortio
/usr/bin/fortio
caishu@ubuntu21-arm64:~$ fortio version
1.22.0 2022-03-20 13:04 b0adf910295107f689dcca6afb9fe2b397cbb977 go1.17
~~~~

Try CLI load test with pipy:

Build pipy reference this doc : https://github.com/flomesh-io/pipy/wiki/HOWTO-:-how-to-build-pipy-on-ubuntu20
~~~~csh
# Run pipy basic echo service 
cd ~/pipy
bin/pipy tutorial/01-hello/hello.js
# Run CLI load test like this : 
fortio load -c 100 -n 1000000 -qps 0 http://127.0.0.1:8080/
~~~~

My local result like this : 
~~~~csh
caishu@ubuntu21-arm64:~$ fortio load -c 100 -n 1000000 -qps 0 http://localhost:8080/
Fortio 1.22.0 running at 0 queries per second, 2->2 procs, for 1000000 calls: http://localhost:8080/
13:07:55 I httprunner.go:87> Starting http test for http://localhost:8080/ with 100 threads at -1.0 qps and parallel warmup
Starting at max qps with 100 thread(s) [gomax 2] for exactly 1000000 calls (10000 per thread + 0)
13:08:00 I periodic.go:693> T006 ended after 4.692337441s : 10000 calls. qps=2131.1340298384134
13:08:00 I periodic.go:693> T080 ended after 4.69263723s : 10000 calls. qps=2130.997882399701
13:08:00 I periodic.go:693> T011 ended after 4.692714521s : 10000 calls. qps=2130.9627839600685
13:08:00 I periodic.go:693> T098 ended after 4.692901394s : 10000 calls. qps=2130.8779282652877
13:08:00 I periodic.go:693> T095 ended after 4.692918602s : 10000 calls. qps=2130.8701147593442
13:08:00 I periodic.go:693> T066 ended after 4.693073601s : 10000 calls. qps=2130.799738122411
13:08:00 I periodic.go:693> T097 ended after 4.693089559s : 10000 calls. qps=2130.792492724301
13:08:00 I periodic.go:693> T047 ended after 4.693145059s : 10000 calls. qps=2130.7672944869014
13:08:00 I periodic.go:693> T004 ended after 4.693158392s : 10000 calls. qps=2130.7612410964202
13:08:00 I periodic.go:693> T041 ended after 4.693309682s : 10000 calls. qps=2130.692555480084
13:08:00 I periodic.go:693> T068 ended after 4.693785178s : 10000 calls. qps=2130.476709260255
13:08:00 I periodic.go:693> T087 ended after 4.693882219s : 10000 calls. qps=2130.4326639304622
13:08:00 I periodic.go:693> T069 ended after 4.693989051s : 10000 calls. qps=2130.384176731221
13:08:00 I periodic.go:693> T062 ended after 4.694013593s : 10000 calls. qps=2130.3730383125885
13:08:00 I periodic.go:693> T036 ended after 4.694199799s : 10000 calls. qps=2130.2885322713128
13:08:00 I periodic.go:693> T076 ended after 4.694309215s : 10000 calls. qps=2130.2388790338773
13:08:00 I periodic.go:693> T045 ended after 4.694412214s : 10000 calls. qps=2130.1921399610605
13:08:00 I periodic.go:693> T073 ended after 4.69445713s : 10000 calls. qps=2130.1717585394163
13:08:00 I periodic.go:693> T085 ended after 4.694533338s : 10000 calls. qps=2130.137178716953
13:08:00 I periodic.go:693> T096 ended after 4.694582879s : 10000 calls. qps=2130.114699802704
13:08:00 I periodic.go:693> T081 ended after 4.694780836s : 10000 calls. qps=2130.0248828058393
13:08:00 I periodic.go:693> T058 ended after 4.694953293s : 10000 calls. qps=2129.9466418355273
13:08:00 I periodic.go:693> T083 ended after 4.695135458s : 10000 calls. qps=2129.8640027437523
13:08:00 I periodic.go:693> T009 ended after 4.69520179s : 10000 calls. qps=2129.833912846587
13:08:00 I periodic.go:693> T008 ended after 4.695328414s : 10000 calls. qps=2129.7764753117435
13:08:00 I periodic.go:693> T075 ended after 4.69537183s : 10000 calls. qps=2129.7567822227193
13:08:00 I periodic.go:693> T060 ended after 4.695472871s : 10000 calls. qps=2129.7109523859926
13:08:00 I periodic.go:693> T064 ended after 4.695543037s : 10000 calls. qps=2129.67912788827
13:08:00 I periodic.go:693> T007 ended after 4.695588162s : 10000 calls. qps=2129.6586614914463
13:08:00 I periodic.go:693> T001 ended after 4.695672369s : 10000 calls. qps=2129.6204705460786
13:08:00 I periodic.go:693> T070 ended after 4.695847785s : 10000 calls. qps=2129.5409173915546
13:08:00 I periodic.go:693> T035 ended after 4.695898617s : 10000 calls. qps=2129.5178656111093
13:08:00 I periodic.go:693> T092 ended after 4.695941575s : 10000 calls. qps=2129.4983849964106
13:08:00 I periodic.go:693> T078 ended after 4.695961784s : 10000 calls. qps=2129.489220732551
13:08:00 I periodic.go:693> T071 ended after 4.695987283s : 10000 calls. qps=2129.4776577017406
13:08:00 I periodic.go:693> T012 ended after 4.696050491s : 10000 calls. qps=2129.448995313198
13:08:00 I periodic.go:693> T090 ended after 4.696112949s : 10000 calls. qps=2129.4206737786026
13:08:00 I periodic.go:693> T029 ended after 4.696139782s : 10000 calls. qps=2129.408506605649
13:08:00 I periodic.go:693> T044 ended after 4.696231031s : 10000 calls. qps=2129.367131640164
13:08:00 I periodic.go:693> T040 ended after 4.696359488s : 10000 calls. qps=2129.3088882040884
13:08:00 I periodic.go:693> T059 ended after 4.696416488s : 10000 calls. qps=2129.283044966603
13:08:00 I periodic.go:693> T065 ended after 4.696437446s : 10000 calls. qps=2129.273542973961
13:08:00 I periodic.go:693> T005 ended after 4.696510695s : 10000 calls. qps=2129.2403338176578
13:08:00 I periodic.go:693> T074 ended after 4.696590111s : 10000 calls. qps=2129.204329877277
13:08:00 I periodic.go:693> T091 ended after 4.696614903s : 10000 calls. qps=2129.193090455941
13:08:00 I periodic.go:693> T034 ended after 4.696648611s : 10000 calls. qps=2129.1778091678066
13:08:00 I periodic.go:693> T052 ended after 4.696666777s : 10000 calls. qps=2129.1695738285925
13:08:00 I periodic.go:693> T000 ended after 4.696697402s : 10000 calls. qps=2129.1556904947056
13:08:00 I periodic.go:693> T099 ended after 4.696805359s : 10000 calls. qps=2129.1067514301053
13:08:00 I periodic.go:693> T067 ended after 4.696858026s : 10000 calls. qps=2129.0828772434347
13:08:00 I periodic.go:693> T088 ended after 4.696883317s : 10000 calls. qps=2129.0714129102985
13:08:00 I periodic.go:693> T042 ended after 4.696923983s : 10000 calls. qps=2129.05297939543
13:08:00 I periodic.go:693> T054 ended after 4.69696015s : 10000 calls. qps=2129.0365855030727
13:08:00 I periodic.go:693> T046 ended after 4.696982025s : 10000 calls. qps=2129.02667005629
13:08:00 I periodic.go:693> T025 ended after 4.697098648s : 10000 calls. qps=2128.973809025269
13:08:00 I periodic.go:693> T018 ended after 4.697171231s : 10000 calls. qps=2128.9409110749107
13:08:00 I periodic.go:693> T026 ended after 4.697200064s : 10000 calls. qps=2128.9278429167625
13:08:00 I periodic.go:693> T093 ended after 4.697255814s : 10000 calls. qps=2128.9025754559425
13:08:00 I periodic.go:693> T049 ended after 4.697282939s : 10000 calls. qps=2128.890281863432
13:08:00 I periodic.go:693> T082 ended after 4.697320522s : 10000 calls. qps=2128.8732487308007
13:08:00 I periodic.go:693> T002 ended after 4.697346813s : 10000 calls. qps=2128.8613334499387
13:08:00 I periodic.go:693> T003 ended after 4.697391688s : 10000 calls. qps=2128.8409960672625
13:08:00 I periodic.go:693> T094 ended after 4.697416562s : 10000 calls. qps=2128.829723319735
13:08:00 I periodic.go:693> T057 ended after 4.697439145s : 10000 calls. qps=2128.8194889430547
13:08:00 I periodic.go:693> T038 ended after 4.697488978s : 10000 calls. qps=2128.796905502819
13:08:00 I periodic.go:693> T056 ended after 4.697552603s : 10000 calls. qps=2128.768072466862
13:08:00 I periodic.go:693> T055 ended after 4.697582936s : 10000 calls. qps=2128.75432669104
13:08:00 I periodic.go:693> T061 ended after 4.69767281s : 10000 calls. qps=2128.713600213464
13:08:00 I periodic.go:693> T032 ended after 4.697724685s : 10000 calls. qps=2128.6900937235323
13:08:00 I periodic.go:693> T033 ended after 4.697765893s : 10000 calls. qps=2128.671421217626
13:08:00 I periodic.go:693> T051 ended after 4.697854808s : 10000 calls. qps=2128.631132441759
13:08:00 I periodic.go:693> T028 ended after 4.697878517s : 10000 calls. qps=2128.6203897809305
13:08:00 I periodic.go:693> T089 ended after 4.697894475s : 10000 calls. qps=2128.613159196174
13:08:00 I periodic.go:693> T043 ended after 4.697980432s : 10000 calls. qps=2128.5742128438055
13:08:00 I periodic.go:693> T021 ended after 4.698009474s : 10000 calls. qps=2128.5610544939486
13:08:00 I periodic.go:693> T039 ended after 4.698161806s : 10000 calls. qps=2128.4920385732667
13:08:00 I periodic.go:693> T010 ended after 4.698236305s : 10000 calls. qps=2128.4582874977377
13:08:00 I periodic.go:693> T027 ended after 4.698316929s : 10000 calls. qps=2128.421762754183
13:08:00 I periodic.go:693> T015 ended after 4.698442887s : 10000 calls. qps=2128.3647030527372
13:08:00 I periodic.go:693> T024 ended after 4.69845497s : 10000 calls. qps=2128.3592295447706
13:08:00 I periodic.go:693> T079 ended after 4.69846997s : 10000 calls. qps=2128.352434696949
13:08:00 I periodic.go:693> T016 ended after 4.698550094s : 10000 calls. qps=2128.316140072636
13:08:00 I periodic.go:693> T077 ended after 4.698630802s : 10000 calls. qps=2128.279582159007
13:08:00 I periodic.go:693> T063 ended after 4.698654301s : 10000 calls. qps=2128.268938166345
13:08:00 I periodic.go:693> T072 ended after 4.698659968s : 10000 calls. qps=2128.2663712855415
13:08:00 I periodic.go:693> T020 ended after 4.698668135s : 10000 calls. qps=2128.2626720348276
13:08:00 I periodic.go:693> T084 ended after 4.69867326s : 10000 calls. qps=2128.260350667584
13:08:00 I periodic.go:693> T030 ended after 4.698728509s : 10000 calls. qps=2128.2353259708198
13:08:00 I periodic.go:693> T048 ended after 4.698786009s : 10000 calls. qps=2128.2092823223097
13:08:00 I periodic.go:693> T023 ended after 4.69885855s : 10000 calls. qps=2128.1764270175786
13:08:00 I periodic.go:693> T050 ended after 4.699068298s : 10000 calls. qps=2128.0814335591085
13:08:00 I periodic.go:693> T031 ended after 4.699128297s : 10000 calls. qps=2128.0542619753887
13:08:00 I periodic.go:693> T017 ended after 4.69913538s : 10000 calls. qps=2128.0510543622604
13:08:00 I periodic.go:693> T053 ended after 4.699164422s : 10000 calls. qps=2128.037902479676
13:08:00 I periodic.go:693> T019 ended after 4.699263588s : 10000 calls. qps=2127.992995654876
13:08:00 I periodic.go:693> T086 ended after 4.69932917s : 10000 calls. qps=2127.9632982168814
13:08:00 I periodic.go:693> T022 ended after 4.699364378s : 10000 calls. qps=2127.947355351894
13:08:00 I periodic.go:693> T037 ended after 4.69953321s : 10000 calls. qps=2127.8709082683554
13:08:00 I periodic.go:693> T014 ended after 4.699820374s : 10000 calls. qps=2127.740893103333
13:08:00 I periodic.go:693> T013 ended after 4.699900957s : 10000 calls. qps=2127.7044115378794
Ended after 4.69994404s : 1000000 calls. qps=2.1277e+05
Aggregated Function Time : count 1000000 avg 0.00046941209 +/- 4.684e-05 min 1.2125e-05 max 0.008105636 sum 469.412092
# range, mid point, percentile, count
>= 1.2125e-05 <= 0.001 , 0.000506063 , 99.98, 999759
> 0.001 <= 0.002 , 0.0015 , 100.00, 218
> 0.002 <= 0.003 , 0.0025 , 100.00, 16
> 0.003 <= 0.004 , 0.0035 , 100.00, 5
> 0.007 <= 0.008 , 0.0075 , 100.00, 1
> 0.008 <= 0.00810564 , 0.00805282 , 100.00, 1
# target 50% 0.000506181
# target 75% 0.00075321
# target 90% 0.000901427
# target 99% 0.000990357
# target 99.9% 0.00099925
Sockets used: 100 (for perfect keepalive, would be 100)
Uniform: false, Jitter: false
Code 200 : 1000000 (100.0 %)
Response Header Sizes : count 1000000 avg 63 +/- 0 min 63 max 63 sum 63000000
Response Body/Total Sizes : count 1000000 avg 74 +/- 0 min 74 max 74 sum 74000000
All done 1000000 calls (plus 0 warmup) 0.469 ms avg, 212768.5 qps
~~~~

Run fortio server and try GUI:
~~~csh
caishu@ubuntu21-arm64:~$ fortio server
Fortio 1.22.0 tcp-echo TCP server listening on [::]:8078
Fortio 1.22.0 udp-echo UDP server listening on [::]:8078
Fortio 1.22.0 grpc 'ping' TCP server listening on [::]:8079
Fortio 1.22.0 https redirector TCP server listening on [::]:8081
Fortio 1.22.0 echo TCP server listening on [::]:8080
Data directory is /home/caishu
UI started - visit:
http://localhost:8080/fortio/
(or any host/ip reachable on this server)
13:22:53 I fortio_main.go:283> Note: not using dynamic flag watching (use -config to set watch directory)
13:22:53 I fortio_main.go:291> All fortio 1.22.0 2022-03-20 13:04 b0adf910295107f689dcca6afb9fe2b397cbb977 go1.17 servers started!
~~~~

Access web GUI in browser: http://192.168.31.191:8080/

Enjoy it~
