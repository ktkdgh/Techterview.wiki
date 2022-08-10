## SSL 인증 
'함께하기'에서 안정적인 실시간 통신환경 구축을 위해 webrtc를 사용했습니다. 프로젝트 초기, 추후 확장성과 편리한 커스트 마이징을 지원하는 SFU 방식의 openvidu를 활용했습니다.하지만 SSL 인증문제, 브라우저간 호환 문제, 디바이스 인식문제가 있었습니다. 따라서 Peer.js와 Socket io를 활용하여 현재 프로젝트에 적합한 P2P 방식의 Mesh로 구현했습니다.

## 동영상 저장 
질문별 답변영상을 사용자 각자의 로컬에 저장하는 방식이었지만, 사용자의 편의성을 증대시키기 위해 답변 영상을 서버에 저장되도록 했습니다. 추가적으로 아마존 s3를 활용하여 백엔드 서버인 EC2와  영상 저장공간을 분리해 서버과부하를 줄였습니다.

<br>

<div class="Box-body markdown-body">
  <div align="center">
     <h1><a href="https://techterview.vercel.app" rel="nofollow"> Techterview 바로가기 👨‍💻</a> 
  </div>
</div>

<br><br>
