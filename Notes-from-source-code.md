
SRS:

## Reference:

```
https://www.cnblogs.com/jimodetiantang/tag/SRS/default.html?page=1
```
## HIGHLIGHTS:
```
1. _st_idle_thread_start( call _ST_VP_IDLE ) is a coroutine used to check the epoll IO even.
2.All the place using thread means it need to be put in a queue for the re-schedule.
3.SWITCH is not a specific way only for thread, some functions like sychroninizaion or SLEEP,ST_POLL,ST_COND_SIGNAL need to SWITCH as well.

```


* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
  * frame #0: 0x0000000100262493 srs`SrsUdpMuxListener::listen(this=0x00000001013057a0) at srs_app_listener.cpp:445:17
    frame #1: 0x0000000100305615 srs`SrsRtcServer::listen_udp(this=0x0000000101106a60) at srs_app_rtc_server.cpp:287:30
    frame #2: 0x00000001003094c5 srs`RtcServerAdapter::run(this=0x0000000101106260) at srs_app_rtc_server.cpp:658:21
    frame #3: 0x0000000100294381 srs`SrsHybridServer::run(this=0x00000001013043c0) at srs_app_hybrid.cpp:169:28
    frame #4: 0x000000010033fdea srs`run_hybrid_server() at srs_main_server.cpp:488:29
    frame #5: 0x000000010033f2a9 srs`run_directly_or_daemon() at srs_main_server.cpp:423:20
    frame #6: 0x000000010033dae0 srs`do_main(argc=3, argv=0x00007ffeefbff670) at srs_main_server.cpp:210:16
    frame #7: 0x000000010033f795 srs`main(argc=3, argv=0x00007ffeefbff670) at srs_main_server.cpp:221:23
    frame #8: 0x00007fff6fc88cc9 libdyld.dylib`start + 1



rocess 84070 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
    frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x000000010110dda0) at srs_app_st.cpp:132:17
   129
   130 	srs_error_t SrsSTCoroutine::start()
   131 	{
-> 132 	    srs_error_t err = srs_success;
   133
   134 	    if (started || disposed) {
   135 	        if (disposed) {
Target 0: (srs) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
  * frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x000000010110dda0) at srs_app_st.cpp:132:17
    frame #1: 0x000000010029a679 srs`SrsRtcPlayStream::start(this=0x000000010140a930) at srs_app_rtc_conn.cpp:497:21
    frame #2: 0x0000000100296fce srs`SrsRtcConnection::on_connection_established(this=0x0000000102017c00) at srs_app_rtc_conn.cpp:2165:28
    frame #3: 0x000000010029682a srs`SrsSecurityTransport::on_dtls_handshake_done(this=0x00000001013518b0) at srs_app_rtc_conn.cpp:143:22
    frame #4: 0x00000001002e6715 srs`SrsDtlsServerImpl::on_handshake_done(this=0x00000001014267e0) at srs_app_rtc_dtls.cpp:847:28
    frame #5: 0x00000001002e5050 srs`SrsDtlsImpl::do_handshake(this=0x00000001014267e0) at srs_app_rtc_dtls.cpp:535:21
    frame #6: 0x00000001002e4781 srs`SrsDtlsImpl::do_on_dtls(this=0x00000001014267e0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:470:16
    frame #7: 0x00000001002e44ce srs`SrsDtlsImpl::on_dtls(this=0x00000001014267e0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:439:16
    frame #8: 0x00000001002e6b6b srs`SrsDtls::on_dtls(this=0x0000000101340dc0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:889:18
    frame #9: 0x0000000100296367 srs`SrsSecurityTransport::on_dtls(this=0x00000001013518b0, data="\x16, nb_data=569) at srs_app_rtc_conn.cpp:119:19
    frame #10: 0x00000001002b036b srs`SrsRtcConnection::on_dtls(this=0x0000000102017c00, data="\x16, nb_data=569) at srs_app_rtc_conn.cpp:1965:24
    frame #11: 0x0000000100305f37 srs`SrsRtcServer::on_udp_packet(this=0x00000001013063e0, skt=0x00000001010d6c20) at srs_app_rtc_server.cpp:366:25
    frame #12: 0x000000010026302c srs`SrsUdpMuxListener::cycle(this=0x0000000101307090) at srs_app_listener.cpp:546:28
    frame #13: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101205420) at srs_app_st.cpp:226:32
    frame #14: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101205420) at srs_app_st.cpp:241:26
    frame #15: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #16: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeef0), arg=0x000000010019e36d, joinable=1, stk_size=19947648) at sched.c:616:9
    frame #17: 0x0000000100135ba9 srs`SrsInotifyWorker::SrsInotifyWorker(this=0x0000000900bfeef0, s=0x0000000900000009) at srs_app_server.cpp:562:5
(lld



Process 84070 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
    frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x000000010140c9f0) at srs_app_st.cpp:132:17
   129
   130 	srs_error_t SrsSTCoroutine::start()
   131 	{
-> 132 	    srs_error_t err = srs_success;
   133
   134 	    if (started || disposed) {
   135 	        if (disposed) {
Target 0: (srs) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
  * frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x000000010140c9f0) at srs_app_st.cpp:132:17
    frame #1: 0x00000001002785e8 srs`SrsHourGlass::start(this=0x000000010140c7f0) at srs_app_hourglass.cpp:56:21
    frame #2: 0x000000010029a728 srs`SrsRtcPlayStream::start(this=0x000000010140a930) at srs_app_rtc_conn.cpp:501:24
    frame #3: 0x0000000100296fce srs`SrsRtcConnection::on_connection_established(this=0x0000000102017c00) at srs_app_rtc_conn.cpp:2165:28
    frame #4: 0x000000010029682a srs`SrsSecurityTransport::on_dtls_handshake_done(this=0x00000001013518b0) at srs_app_rtc_conn.cpp:143:22
    frame #5: 0x00000001002e6715 srs`SrsDtlsServerImpl::on_handshake_done(this=0x00000001014267e0) at srs_app_rtc_dtls.cpp:847:28
    frame #6: 0x00000001002e5050 srs`SrsDtlsImpl::do_handshake(this=0x00000001014267e0) at srs_app_rtc_dtls.cpp:535:21
    frame #7: 0x00000001002e4781 srs`SrsDtlsImpl::do_on_dtls(this=0x00000001014267e0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:470:16
    frame #8: 0x00000001002e44ce srs`SrsDtlsImpl::on_dtls(this=0x00000001014267e0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:439:16
    frame #9: 0x00000001002e6b6b srs`SrsDtls::on_dtls(this=0x0000000101340dc0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:889:18
    frame #10: 0x0000000100296367 srs`SrsSecurityTransport::on_dtls(this=0x00000001013518b0, data="\x16, nb_data=569) at srs_app_rtc_conn.cpp:119:19
    frame #11: 0x00000001002b036b srs`SrsRtcConnection::on_dtls(this=0x0000000102017c00, data="\x16, nb_data=569) at srs_app_rtc_conn.cpp:1965:24
    frame #12: 0x0000000100305f37 srs`SrsRtcServer::on_udp_packet(this=0x00000001013063e0, skt=0x00000001010d6c20) at srs_app_rtc_server.cpp:366:25
    frame #13: 0x000000010026302c srs`SrsUdpMuxListener::cycle(this=0x0000000101307090) at srs_app_listener.cpp:546:28
    frame #14: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101205420) at srs_app_st.cpp:226:32
    frame #15: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101205420) at srs_app_st.cpp:241:26
    frame #16: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #17: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeef0), arg=0x000000010019e36d, joinable=1, stk_size=19947648) at sched.c:616:9
    frame #18: 0x0000000100135ba9 srs`SrsInotifyWorker::SrsInotifyWorker(this=0x0000000900bfeef0, s=0x0000000900000009) at srs_app_server.cpp:562:5
(lldb)



Process 84070 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
    frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x0000000101413cd0) at srs_app_st.cpp:132:17
   129
   130 	srs_error_t SrsSTCoroutine::start()
   131 	{
-> 132 	    srs_error_t err = srs_success;
   133
   134 	    if (started || disposed) {
   135 	        if (disposed) {
Target 0: (srs) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
  * frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x0000000101413cd0) at srs_app_st.cpp:132:17
    frame #1: 0x0000000100297ee8 srs`SrsRtcPLIWorker::start(this=0x000000010140ca60) at srs_app_rtc_conn.cpp:324:22
    frame #2: 0x000000010029a775 srs`SrsRtcPlayStream::start(this=0x000000010140a930) at srs_app_rtc_conn.cpp:505:29
    frame #3: 0x0000000100296fce srs`SrsRtcConnection::on_connection_established(this=0x0000000102017c00) at srs_app_rtc_conn.cpp:2165:28
    frame #4: 0x000000010029682a srs`SrsSecurityTransport::on_dtls_handshake_done(this=0x00000001013518b0) at srs_app_rtc_conn.cpp:143:22
    frame #5: 0x00000001002e6715 srs`SrsDtlsServerImpl::on_handshake_done(this=0x00000001014267e0) at srs_app_rtc_dtls.cpp:847:28
    frame #6: 0x00000001002e5050 srs`SrsDtlsImpl::do_handshake(this=0x00000001014267e0) at srs_app_rtc_dtls.cpp:535:21
    frame #7: 0x00000001002e4781 srs`SrsDtlsImpl::do_on_dtls(this=0x00000001014267e0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:470:16
    frame #8: 0x00000001002e44ce srs`SrsDtlsImpl::on_dtls(this=0x00000001014267e0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:439:16
    frame #9: 0x00000001002e6b6b srs`SrsDtls::on_dtls(this=0x0000000101340dc0, data="\x16, nb_data=569) at srs_app_rtc_dtls.cpp:889:18
    frame #10: 0x0000000100296367 srs`SrsSecurityTransport::on_dtls(this=0x00000001013518b0, data="\x16, nb_data=569) at srs_app_rtc_conn.cpp:119:19
    frame #11: 0x00000001002b036b srs`SrsRtcConnection::on_dtls(this=0x0000000102017c00, data="\x16, nb_data=569) at srs_app_rtc_conn.cpp:1965:24
    frame #12: 0x0000000100305f37 srs`SrsRtcServer::on_udp_packet(this=0x00000001013063e0, skt=0x00000001010d6c20) at srs_app_rtc_server.cpp:366:25
    frame #13: 0x000000010026302c srs`SrsUdpMuxListener::cycle(this=0x0000000101307090) at srs_app_listener.cpp:546:28
    frame #14: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101205420) at srs_app_st.cpp:226:32
    frame #15: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101205420) at srs_app_st.cpp:241:26
    frame #16: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #17: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeef0), arg=0x000000010019e36d, joinable=1, stk_size=19947648) at sched.c:616:9
    frame #18: 0x0000000100135ba9 srs`SrsInotifyWorker::SrsInotifyWorker(this=0x0000000900bfeef0, s=0x0000000900000009) at srs_app_server.cpp:562:5
(lldb)



Target 0: (srs) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
  * frame #0: 0x0000000100312259 srs`SrsRtcFromRtmpBridger::on_unpublish(this=0x0000000101308330) at srs_app_rtc_source.cpp:672:11
    frame #1: 0x000000010016b201 srs`SrsSource::on_unpublish(this=0x0000000101209970) at srs_app_source.cpp:2571:18
    frame #2: 0x0000000100156e77 srs`SrsRtmpConn::release_publish(this=0x0000000101206090, source=0x0000000101209970) at srs_app_rtmp_conn.cpp:984:17
    frame #3: 0x0000000100155f15 srs`SrsRtmpConn::publishing(this=0x0000000101206090, source=0x0000000101209970) at srs_app_rtmp_conn.cpp:865:9
    frame #4: 0x0000000100152cb0 srs`SrsRtmpConn::stream_service_cycle(this=0x0000000101206090) at srs_app_rtmp_conn.cpp:565:20
    frame #5: 0x00000001001516f2 srs`SrsRtmpConn::service_cycle(this=0x0000000101206090) at srs_app_rtmp_conn.cpp:419:15
    frame #6: 0x000000010014fdbc srs`SrsRtmpConn::do_cycle(this=0x0000000101206090) at srs_app_rtmp_conn.cpp:232:16
    frame #7: 0x000000010015a3b3 srs`SrsRtmpConn::cycle(this=0x0000000101206090) at srs_app_rtmp_conn.cpp:1445:23
    frame #8: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101206330) at srs_app_st.cpp:226:32
    frame #9: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101206330) at srs_app_st.cpp:241:26
    frame #10: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #11: 0x0000000100342318 srs`st_thread_create(start=(0x00000001010fab38), arg=0x0000000101206330, joinable=1, stk_size=65536) at sched.c:616:9
(lldb)





* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
  * frame #0: 0x00000001002ad578 srs`SrsRtcConnection::create_player(this=0x0000000103034200, req=0x0000000101717d48, sub_relations=size=2) at srs_app_rtc_conn.cpp:3372:17
    frame #1: 0x00000001002aa95a srs`SrsRtcConnection::add_player(this=0x0000000103034200, req=0x0000000101717d48, remote_sdp=0x0000000101717e60, local_sdp=0x0000000101717af0) at srs_app_rtc_conn.cpp:1850:16
    frame #2: 0x00000001003068e0 srs`SrsRtcServer::do_create_session(this=0x00000001013063e0, session=0x0000000103034200, req=0x0000000101717d48, remote_sdp=0x0000000101717e60, local_sdp=0x0000000101717af0, mock_eip="", publish=false, dtls=true, srtp=true) at srs_app_rtc_server.cpp:444:29
    frame #3: 0x00000001003066dc srs`SrsRtcServer::create_session(this=0x00000001013063e0, req=0x0000000101717d48, remote_sdp=0x0000000101717e60, local_sdp=0x0000000101717af0, mock_eip="", publish=false, dtls=true, srtp=true, psession=0x0000000101717a40) at srs_app_rtc_server.cpp:421:16
    frame #4: 0x000000010032859e srs`SrsGoApiRtcPlay::do_serve_http(this=0x0000000101205490, w=0x0000000101718998, r=0x0000000101309740, res=0x0000000101106090) at srs_app_rtc_api.cpp:194:25
    frame #5: 0x0000000100326ce0 srs`SrsGoApiRtcPlay::serve_http(this=0x0000000101205490, w=0x0000000101718998, r=0x0000000101309740) at srs_app_rtc_api.cpp:67:16
    frame #6: 0x00000001000eb925 srs`SrsHttpServeMux::serve_http(this=0x0000000101305e30, w=0x0000000101718998, r=0x0000000101309740) at srs_http_stack.cpp:732:19
    frame #7: 0x00000001000ecb5f srs`SrsHttpCorsMux::serve_http(this=0x0000000101405b60, w=0x0000000101718998, r=0x0000000101309740) at srs_http_stack.cpp:880:18
    frame #8: 0x0000000100210e30 srs`SrsHttpConn::process_request(this=0x0000000101405fb0, w=0x0000000101718998, r=0x0000000101309740, rid=1) at srs_app_http_conn.cpp:250:22
    frame #9: 0x000000010021094a srs`SrsHttpConn::process_requests(this=0x0000000101405fb0, preq=0x0000000101718ae0) at srs_app_http_conn.cpp:223:20
    frame #10: 0x000000010021035a srs`SrsHttpConn::do_cycle(this=0x0000000101405fb0) at srs_app_http_conn.cpp:177:11
    frame #11: 0x000000010020fc13 srs`SrsHttpConn::cycle(this=0x0000000101405fb0) at srs_app_http_conn.cpp:122:23
    frame #12: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x00000001013090e0) at srs_app_st.cpp:226:32
    frame #13: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x00000001013090e0) at srs_app_st.cpp:241:26
    frame #14: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #15: 0x0000000100342318 srs`st_thread_create(start=(0x0000000101510b00), arg=0x00000001013090e0, joinable=1, stk_size=65536) at sched.c:616:9






 thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
    frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x0000000101340d50) at srs_app_st.cpp:132:17
   129
   130 	srs_error_t SrsSTCoroutine::start()
   131 	{
-> 132 	    srs_error_t err = srs_success;
   133
   134 	    if (started || disposed) {
   135 	        if (disposed) {
Target 0: (srs) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 2.1
  * frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x0000000101340d50) at srs_app_st.cpp:132:17
    frame #1: 0x00000001002785e8 srs`SrsHourGlass::start(this=0x00000001013102c0) at srs_app_hourglass.cpp:56:21
    frame #2: 0x00000001002af126 srs`SrsRtcConnection::initialize(this=0x0000000102017c00, r=0x0000000101782d48, dtls=true, srtp=true, username="cph3t80f:ZkfM") at srs_app_rtc_conn.cpp:1925:24
    frame #3: 0x00000001003074e6 srs`SrsRtcServer::do_create_session(this=0x00000001013063e0, session=0x0000000102017c00, req=0x0000000101782d48, remote_sdp=0x0000000101782e60, local_sdp=0x0000000101782af0, mock_eip="", publish=false, dtls=true, srtp=true) at srs_app_rtc_server.cpp:501:25
    frame #4: 0x00000001003066dc srs`SrsRtcServer::create_session(this=0x00000001013063e0, req=0x0000000101782d48, remote_sdp=0x0000000101782e60, local_sdp=0x0000000101782af0, mock_eip="", publish=false, dtls=true, srtp=true, psession=0x0000000101782a40) at srs_app_rtc_server.cpp:421:16
    frame #5: 0x000000010032859e srs`SrsGoApiRtcPlay::do_serve_http(this=0x0000000101205490, w=0x0000000101783998, r=0x00000001014223c0, res=0x0000000101340550) at srs_app_rtc_api.cpp:194:25
    frame #6: 0x0000000100326ce0 srs`SrsGoApiRtcPlay::serve_http(this=0x0000000101205490, w=0x0000000101783998, r=0x00000001014223c0) at srs_app_rtc_api.cpp:67:16
    frame #7: 0x00000001000eb925 srs`SrsHttpServeMux::serve_http(this=0x0000000101305e30, w=0x0000000101783998, r=0x00000001014223c0) at srs_http_stack.cpp:732:19
    frame #8: 0x00000001000ecb5f srs`SrsHttpCorsMux::serve_http(this=0x0000000101314f30, w=0x0000000101783998, r=0x00000001014223c0) at srs_http_stack.cpp:880:18
    frame #9: 0x0000000100210e30 srs`SrsHttpConn::process_request(this=0x0000000101342690, w=0x0000000101783998, r=0x00000001014223c0, rid=1) at srs_app_http_conn.cpp:250:22
    frame #10: 0x000000010021094a srs`SrsHttpConn::process_requests(this=0x0000000101342690, preq=0x0000000101783ae0) at srs_app_http_conn.cpp:223:20
    frame #11: 0x000000010021035a srs`SrsHttpConn::do_cycle(this=0x0000000101342690) at srs_app_http_conn.cpp:177:11
    frame #12: 0x000000010020fc13 srs`SrsHttpConn::cycle(this=0x0000000101342690) at srs_app_http_conn.cpp:122:23
    frame #13: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x000000010134dce0) at srs_app_st.cpp:226:32
    frame #14: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x000000010134dce0) at srs_app_st.cpp:241:26
    frame #15: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #16: 0x0000000100342318 srs`st_thread_create(start=(0x0000000101510b00), arg=0x000000010134dce0, joinable=1, stk_size=65536) at sched.c:616:9
(lldb)


state thread:
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 11.1
  * frame #0: 0x000000010019eb67 srs`SrsSTCoroutine::cycle(this=0x0000000101204bf0) at srs_app_st.cpp:219:9
    frame #1: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101204bf0) at srs_app_st.cpp:241:26
    frame #2: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #3: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfee80), arg=0x0000000000000000, joinable=1, stk_size=17856048) at sched.c:616:9


(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 12.1
  * frame #0: 0x0000000100262c47 srs`SrsUdpMuxListener::cycle(this=0x0000000101404b10) at srs_app_listener.cpp:502:17
    frame #1: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101404be0) at srs_app_st.cpp:226:32
    frame #2: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101404be0) at srs_app_st.cpp:241:26
    frame #3: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #4: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfee80), arg=0x000000010019e36d, joinable=1, stk_size=18892176) at sched.c:616:9
    frame #5: 0x0000000100135ba9 srs`SrsInotifyWorker::SrsInotifyWorker(this=0x0000000900bfee80, s=0x0000000900000009) at srs_app_server.cpp:562:5
(lldb)


ldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 14.1
  * frame #0: 0x0000000100261590 srs`SrsTcpListener::cycle(this=0x0000000101405030) at srs_app_listener.cpp:262:17
    frame #1: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x00000001014050a0) at srs_app_st.cpp:226:32
    frame #2: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x00000001014050a0) at srs_app_st.cpp:241:26
    frame #3: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #4: 0x0000000100342318 srs`st_thread_create(start=(0x00000001014052e0), arg=0x000000010034363f, joinable=32766, stk_size=-272635024) at sched.c:616:9

(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 15.1
  * frame #0: 0x00000001001130c8 srs`srs_accept(stfd=0x0000000101106dd0, addr=0x0000000000000000, addrlen=0x0000000000000000, timeout=-1) at srs_service_st.cpp:431:47
    frame #1: 0x0000000100261607 srs`SrsTcpListener::cycle(this=0x0000000101106d90) at srs_app_listener.cpp:269:26
    frame #2: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101106e00) at srs_app_st.cpp:226:32
    frame #3: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101106e00) at srs_app_st.cpp:241:26
    frame #4: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #5: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeb70), arg=0x00000001010b4e60, joinable=0, stk_size=1000000) at sched.c:616:9


* thread #1, queue = 'com.apple.main-thread', stop reason = step over
  * frame #0: 0x0000000100341964 srs`st_poll(pds=0x0000000101522c08, npds=1, timeout=18446744073709551615) at sched.c:73:9
    frame #1: 0x000000010034470b srs`st_netfd_poll(fd=0x0000000101106e70, how=1, timeout=18446744073709551615) at io.c:230:14
    frame #2: 0x0000000100344817 srs`st_accept(fd=0x0000000101106e70, addr=0x0000000000000000, addrlen=0x0000000000000000, timeout=18446744073709551615) at io.c:271:13
    frame #3: 0x00000001001130e0 srs`srs_accept(stfd=0x0000000101106e70, addr=0x0000000000000000, addrlen=0x0000000000000000, timeout=-1) at srs_service_st.cpp:431:25
    frame #4: 0x0000000100261607 srs`SrsTcpListener::cycle(this=0x0000000101205e00) at srs_app_listener.cpp:269:26
    frame #5: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101106f10) at srs_app_st.cpp:226:32
    frame #6: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101106f10) at srs_app_st.cpp:241:26
    frame #7: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #8: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeb70), arg=0x00000001010b4e60, joinable=0, stk_size=1000000) at sched.c:616:9


(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = step over
  * frame #0: 0x0000000100341cd7 srs`_st_vp_schedule at sched.c:132:5
    frame #1: 0x0000000100341a8f srs`st_poll(pds=0x0000000101546c18, npds=1, timeout=18446744073709551615) at sched.c:91:5
    frame #2: 0x000000010034470b srs`st_netfd_poll(fd=0x0000000101106ad0, how=1, timeout=18446744073709551615) at io.c:230:14
    frame #3: 0x0000000100344a39 srs`st_read(fd=0x0000000101106ad0, buf=0x0000000101546cdc, nbyte=4, timeout=18446744073709551615) at io.c:447:13
    frame #4: 0x0000000100113120 srs`srs_read(stfd=0x0000000101106ad0, buf=0x0000000101546cdc, nbyte=4, timeout=-1) at srs_service_st.cpp:436:12
    frame #5: 0x0000000100135ae6 srs`SrsSignalManager::cycle(this=0x0000000101204910) at srs_app_server.cpp:533:9
    frame #6: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101204940) at srs_app_st.cpp:226:32
    frame #7: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101204940) at srs_app_st.cpp:241:26
    frame #8: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #9: 0x0000000100342318 srs`st_thread_create(start=(0x0000000101107670), arg=0x000000010034233a, joinable

* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 24.1
  * frame #0: 0x0000000100341c29 srs`_st_vp_schedule at sched.c:120:23
    frame #1: 0x000000010034363f srs`st_usleep(usecs=3000000) at sync.c:131:5
    frame #2: 0x0000000100112f25 srs`srs_usleep(usecs=3000000) at srs_service_st.cpp:391:12
    frame #3: 0x000000010021dae5 srs`SrsIngester::cycle(this=0x0000000101204b10) at srs_app_ingest.cpp:216:9
    frame #4: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101107630) at srs_app_st.cpp:226:32
    frame #5: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101107630) at srs_app_st.cpp:241:26
    frame #6: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #7: 0x0000000100342318 srs`st_thread_create(start=(srs`SrsSTCoroutine::pfn(void*) at srs_app_st.cpp:238), arg=0x0000000101107630, joinable=1, stk_size=65536) at sched.c:616:9
    frame #8: 0x000000010019e7c5 srs`SrsSTCoroutine::start(this=0x0000000101107630) at srs_app_st.cpp:148:30

* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 24.1
  * frame #0: 0x0000000100341c29 srs`_st_vp_schedule at sched.c:120:23
    frame #1: 0x000000010034363f srs`st_usleep(usecs=1000000) at sync.c:131:5
    frame #2: 0x0000000100112f25 srs`srs_usleep(usecs=1000000) at srs_service_st.cpp:391:12
    frame #3: 0x000000010013aba7 srs`SrsServer::do_cycle(this=0x0000000101204590) at srs_app_server.cpp:1252:13
    frame #4: 0x0000000100139f71 srs`SrsServer::cycle(this=0x0000000101204590) at srs_app_server.cpp:1115:12
    frame #5: 0x0000000100293c58 srs`SrsServerAdapter::run(this=0x0000000101204480) at srs_app_hybrid.cpp:94:21
    frame #6: 0x00000001002943e8 srs`SrsHybridServer::run(this=0x00000001014040a0) at srs_app_hybrid.cpp:175:31
    frame #7: 0x000000010033fdea srs`run_hybrid_server() at srs_main_server.cpp:488:29
    frame #8: 0x000000010033f2a9 srs`run_directly_or_daemon() at srs_main_server.cpp:423:20
    frame #9: 0x000000010033dae0 srs`do_main(argc=3, argv=0x00007ffeefbff670) at srs_main_server.cpp:210:16
    frame #10: 0x000000010033f795 srs`main(argc=3, argv=0x00007ffeefbff670) at srs_main_server.cpp:221:23
    frame #11: 0x00007fff6fc88cc9 libdyld.dylib`start + 1

Target 0: (srs) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = step over
  * frame #0: 0x0000000100341c3a srs`_st_vp_schedule at sched.c:122:18
    frame #1: 0x000000010034363f srs`st_usleep(usecs=1000000) at sync.c:131:5
    frame #2: 0x0000000100112f25 srs`srs_usleep(usecs=1000000) at srs_service_st.cpp:391:12
    frame #3: 0x00000001002788f4 srs`SrsHourGlass::cycle(this=0x0000000101204bb0) at srs_app_hourglass.cpp:105:9
    frame #4: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101204bf0) at srs_app_st.cpp:226:32
    frame #5: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101204bf0) at srs_app_st.cpp:241:26
    frame #6: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #7: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfee80), arg=0x0000000000000000, joinable=1, stk_size=17856048) at sched.c:616:9

* thread #1, queue = 'com.apple.main-thread', stop reason = step over
  * frame #0: 0x0000000100341c82 srs`_st_vp_schedule at sched.c:128:5
    frame #1: 0x00000001003424d0 srs`_st_idle_thread_start(arg=0x0000000000000000) at sched.c:231:9
    frame #2: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #3: 0x0000000100342318 srs`st_thread_create(start=(0x0000000101107630), arg=0x00000000efbfee20, joinable=1, stk_size=18893584) at sched.c:616:9


sequence:

(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 24.1
  * frame #0: 0x0000000100341c29 srs`_st_vp_schedule at sched.c:120:23
    frame #1: 0x000000010034363f srs`st_usleep(usecs=1000000) at sync.c:131:5
    frame #2: 0x0000000100112f25 srs`srs_usleep(usecs=1000000) at srs_service_st.cpp:391:12
    frame #3: 0x000000010013aba7 srs`SrsServer::do_cycle(this=0x0000000101204590) at srs_app_server.cpp:1252:13
    frame #4: 0x0000000100139f71 srs`SrsServer::cycle(this=0x0000000101204590) at srs_app_server.cpp:1115:12
    frame #5: 0x0000000100293c58 srs`SrsServerAdapter::run(this=0x0000000101204480) at srs_app_hybrid.cpp:94:21
    frame #6: 0x00000001002943e8 srs`SrsHybridServer::run(this=0x00000001014040a0) at srs_app_hybrid.cpp:175:31
    frame #7: 0x000000010033fdea srs`run_hybrid_server() at srs_main_server.cpp:488:29
    frame #8: 0x000000010033f2a9 srs`run_directly_or_daemon() at srs_main_server.cpp:423:20
    frame #9: 0x000000010033dae0 srs`do_main(argc=3, argv=0x00007ffeefbff670) at srs_main_server.cpp:210:16
    frame #10: 0x000000010033f795 srs`main(argc=3, argv=0x00007ffeefbff670) at srs_main_server.cpp:221:23
    frame #11: 0x00007fff6fc88cc9 libdyld.dylib`start + 1


(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 24.1
  * frame #0: 0x0000000100341c29 srs`_st_vp_schedule at sched.c:120:23
    frame #1: 0x000000010034363f srs`st_usleep(usecs=1000000) at sync.c:131:5
    frame #2: 0x0000000100112f25 srs`srs_usleep(usecs=1000000) at srs_service_st.cpp:391:12
    frame #3: 0x00000001002788f4 srs`SrsHourGlass::cycle(this=0x0000000101204bb0) at srs_app_hourglass.cpp:105:9
    frame #4: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101204bf0) at srs_app_st.cpp:226:32
    frame #5: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101204bf0) at srs_app_st.cpp:241:26
    frame #6: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #7: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfee80), arg=0x0000000000000000, joinable=1, stk_size=17856048) at sched.c:616:9


(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 24.1
  * frame #0: 0x0000000100341c29 srs`_st_vp_schedule at sched.c:120:23
    frame #1: 0x000000010034363f srs`st_usleep(usecs=3000000) at sync.c:131:5
    frame #2: 0x0000000100112f25 srs`srs_usleep(usecs=3000000) at srs_service_st.cpp:391:12
    frame #3: 0x000000010021dae5 srs`SrsIngester::cycle(this=0x0000000101204b10) at srs_app_ingest.cpp:216:9
    frame #4: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101107630) at srs_app_st.cpp:226:32
    frame #5: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101107630) at srs_app_st.cpp:241:26
    frame #6: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #7: 0x0000000100342318 srs`st_thread_create(start=(srs`SrsSTCoroutine::pfn(void*) at srs_app_st.cpp:238), arg=0x0000000101107630, joinable=1, stk_size=65536) at sched.c:616:9
    frame #8: 0x000000010019e7c5 srs`SrsSTCoroutine::start(this=0x0000000101107630) at srs_app_st.cpp:148:30
(lldb)


(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 24.1
  * frame #0: 0x0000000100341c29 srs`_st_vp_schedule at sched.c:120:23
    frame #1: 0x00000001003424d0 srs`_st_idle_thread_start(arg=0x0000000000000000) at sched.c:231:9
    frame #2: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #3: 0x0000000100342318 srs`st_thread_create(start=(0x0000000101107630), arg=0x00000000efbfee20, joinable=1, stk_size=18893584) at sched.c:616:9


HTTP REQUST:
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 16.1
  * frame #0: 0x00000001003447b8 srs`st_accept(fd=0x0000000101106e70, addr=0x0000000000000000, addrlen=0x0000000000000000, timeout=18446744073709551615) at io.c:265:27
    frame #1: 0x00000001001130e0 srs`srs_accept(stfd=0x0000000101106e70, addr=0x0000000000000000, addrlen=0x0000000000000000, timeout=-1) at srs_service_st.cpp:431:25
    frame #2: 0x0000000100261607 srs`SrsTcpListener::cycle(this=0x0000000101205e00) at srs_app_listener.cpp:269:26
    frame #3: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101106f10) at srs_app_st.cpp:226:32
    frame #4: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101106f10) at srs_app_st.cpp:241:26
    frame #5: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #6: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeb70), arg=0x00000001010a2e60, joinable=0, stk_size=1000000) at sched.c:616:9

lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 5.1
  * frame #0: 0x000000010019e6e0 srs`SrsSTCoroutine::start(this=0x0000000101405600) at srs_app_st.cpp:132:17
    frame #1: 0x000000010020fb78 srs`SrsHttpConn::start(this=0x0000000101107d10) at srs_app_http_conn.cpp:113:21
    frame #2: 0x0000000100212dcf srs`SrsResponseOnlyHttpConn::start(this=0x0000000101107cc0) at srs_app_http_conn.cpp:479:18
    frame #3: 0x000000010013d1ef srs`SrsServer::accept_client(this=0x0000000101204590, type=SrsListenerHttpStream, stfd=0x0000000101405110) at srs_app_server.cpp:1621:22
    frame #4: 0x000000010013317e srs`SrsBufferListener::on_tcp_client(this=0x0000000101205d90, stfd=0x0000000101405110) at srs_app_server.cpp:176:31
    frame #5: 0x00000001002616b6 srs`SrsTcpListener::cycle(this=0x0000000101205e00) at srs_app_listener.cpp:278:29
    frame #6: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101106f10) at srs_app_st.cpp:226:32
    frame #7: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101106f10) at srs_app_st.cpp:241:26
    frame #8: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #9: 0x0000000100342318 srs`st_thread_create(start=(0x00007ffeefbfeb70), arg=0x00000001010a2e60, joinable=0, stk_size=1000000) at sched.c:616:9
(lldb)

(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = step over
  * frame #0: 0x00000001000d543b srs`SrsFastStream::grow(this=0x0000000101107ec0, reader=0x0000000101107c40, required_size=1) at srs_protocol_stream.cpp:178:18
    frame #1: 0x000000010011cb0f srs`SrsHttpParser::parse_message_imp(this=0x0000000101107da0, reader=0x0000000101107c40) at srs_service_http_conn.cpp:176:28
    frame #2: 0x000000010011c422 srs`SrsHttpParser::parse_message(this=0x0000000101107da0, reader=0x0000000101107c40, ppmsg=0x000000010179b968) at srs_service_http_conn.cpp:114:16
    frame #3: 0x000000010021062a srs`SrsHttpConn::process_requests(this=0x0000000101107d10, preq=0x000000010179bae0) at srs_app_http_conn.cpp:199:28
    frame #4: 0x000000010021035a srs`SrsHttpConn::do_cycle(this=0x0000000101107d10) at srs_app_http_conn.cpp:177:11
    frame #5: 0x000000010020fc13 srs`SrsHttpConn::cycle(this=0x0000000101107d10) at srs_app_http_conn.cpp:122:23
    frame #6: 0x000000010019ec28 srs`SrsSTCoroutine::cycle(this=0x0000000101405600) at srs_app_st.cpp:226:32
    frame #7: 0x000000010019e8a1 srs`SrsSTCoroutine::pfn(arg=0x0000000101405600) at srs_app_st.cpp:241:26
    frame #8: 0x0000000100342b58 srs`_st_thread_main at sched.c:337:22
    frame #9: 0x0000000100342318 srs`st_thread_create(start=(0x0000000101522b00), arg=0x0000000101206ee0, joinable=1, stk_size=65536) at sched.c:616:9
(lldb)




