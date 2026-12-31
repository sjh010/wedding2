# 모바일 청첩장 (wedding2)

GitHub Pages: **https://sjh010.github.io/wedding2/**

### 카카오톡 공유 (4002 오류 시)

지도와 별도로 **카카오톡 공유** 설정이 필요합니다.

1. [Kakao Developers](https://developers.kakao.com) → 앱 → **카카오톡 공유** 사용 ON  
2. **앱 설정 → 플랫폼 → Web** → JavaScript 키 **사이트 도메인**: `https://sjh010.github.io`  
3. **앱 → 제품 링크 관리 → 웹 도메인** 에도 동일하게 `https://sjh010.github.io` 추가 (공유 URL 링크 허용)

로컬 확인:

```sh
cd /Users/jeonghwanso/workspace/wedding2
python3 -m http.server 8000
```

`http://localhost:8000/`

개발 본체는 `wedding/wedding_v2/`와 동기화할 때 `index.html`의 `assets/` 경로를 유지하세요.