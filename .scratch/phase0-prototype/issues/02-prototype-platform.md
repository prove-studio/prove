# 02: 프로토타입 플랫폼과 기술 스택

Type: grilling
Status: open
Blocked by: 01, 05, 07

## Question

프로토타입을 어떤 플랫폼·스택으로 만드는가? 후보: React Native(Expo) 실기기 앱 / 모바일 웹(PWA) / Flutter. 스피커로 AI 음성이 나오는 동안의 에코, 무음 판단, iOS 오디오 세션 제약을 실기기에서 검증할 수 있어야 한다. 백엔드(대본 생성·API 키 보관)를 어디에 둘지도 같이 정한다.

## Recommended answer (제안)

Expo(React Native + TypeScript) 실기기 앱 + 얇은 백엔드(API 키 보관·LLM 호출 프록시). 최종 타깃이 iOS/Android이고 오디오 동작은 실기기에서만 믿을 수 있다.
