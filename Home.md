* 테스트 결과 기록
* 테스트 방법
** 더미 클라이언트 커넥션 100개 접속 후 초당 800개씩 메시지 전송(100 x 800 = 80000).
** 서버에서는 받은 메시지를 클라이언트에게 다시 전송 하여 송,수신 시간 측정.

코드 수정 전
!https://github.com/sunduk/FreeNet/blob/master/test_result/20160808_before.png?raw=true!

코드 수정 후(불필요한 복사, 락 제거)
!https://github.com/sunduk/FreeNet/blob/master/test_result/20160808_after.png?raw=true!
