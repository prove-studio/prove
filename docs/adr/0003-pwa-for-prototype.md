# 프로토타입은 네이티브 앱이 아니라 PWA로 만든다

최종 목표는 iOS·Android 앱이지만, Phase 0 프로토타입은 Next.js(TypeScript) PWA로 만들어 Vercel에 배포한다. 백엔드는 같은 프로젝트의 API 라우트로 둔다. 테스트할 배우에게 링크만 보내면 되고(스토어 심사나 TestFlight가 필요 없음), 고친 내용이 push 즉시 반영되기 때문이다. 대가로 iOS Safari의 오디오 제약(에코 제거, 자동재생)과 카메라 녹화 제약을 떠안는다. Android에서는 제조사마다 에코 제거 동작이 다르다는 위험도 있다. 그래서 첫 작업으로 iPhone Safari와 Android Chrome 검증(이슈 #18)을 하고, 실패하면 Expo(React Native)로 바꾼다.

## Considered Options

- Expo(React Native): 실기기 오디오 제어가 가장 확실하고 OTA 업데이트로 빌드 없이 반영할 수도 있다. 하지만 테스트 배포에 스토어나 개발 빌드가 필요하다.
- Flutter: 팀 경험과 웹 재사용성을 고려하지 않았다.
