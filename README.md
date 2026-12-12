# dongsi-wifi

동시약국 손님용 무료 와이파이 첫 화면 사본입니다.
손님용 공유기(ipTIME AX3000SM)의 '공지/광고' 기능이 이 주소를 띄웁니다.

- 원본: dongsi-vet-site 저장소의 `src_wifi/index.html` (dongsipharm.com/wifi/)
- 사본을 따로 두는 이유: dongsipharm.com(Cloudflare)은 접속 주소를 숨기는 ECH가 켜져 있습니다. 그래서 공유기가 허용된 주소인지 알아보지 못하고, 안드로이드에서 첫 화면이 막힙니다(2026-12-12 확인). GitHub Pages는 ECH를 쓰지 않습니다.
- 원본을 고치면 이 파일도 똑같이 바꿔서 올려야 합니다.

## 주소 (2026-12-12 추가)
- 손님 공유기(AX3000SM) 첫 화면 주소: https://wifi.dongsipharm.com/
- Cloudflare DNS에 `wifi` A 레코드 1개(185.199.110.153, DNS 전용·회색 구름)만 둔다.
  - IP가 1개여야 공유기가 버튼 누르기 전에도 이 주소를 열어 준다.
  - 주황 구름(프록시)을 켜면 ECH가 붙어 안드로이드에서 다시 오류가 난다.
