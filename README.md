# 모바일 청첩장 (wedding2)

GitHub Pages: **https://sjh010.github.io/wedding2/**

### 카카오톡 공유 (4002 오류 시)

지도와 별도로 **카카오톡 공유** 설정이 필요합니다.

1. [Kakao Developers](https://developers.kakao.com) → 앱 → **카카오톡 공유** 사용 ON  
2. **앱 설정 → 플랫폼 → Web** → JavaScript 키 **사이트 도메인**: `https://sjh010.github.io`  
3. **앱 → 제품 링크 관리 → 웹 도메인** 에도 `https://sjh010.github.io` 추가  
   - feed만 보내면 사진·글만 가고 **버튼 링크가 빠지는** 경우가 많아, 공유는 **스크랩(링크 미리보기)** 을 먼저 씁니다.  
   - 그래도 카드에 링크가 없으면 **「링크 복사」** 후 채팅에 붙여넣기(URL 한 줄이면 미리보기 생성).

로컬 확인:

```sh
cd /Users/jeonghwanso/workspace/wedding2
python3 -m http.server 8000
```

`http://localhost:8000/` (기본 **Editorial**)

**스타일:** `editorial`(기본) · `tape` — 테이프 카드는 `?style=tape`. Editorial은 [MOID Editorial Mono](https://moid.co.kr/samples/editorial-mono) 참고. `CONFIG.style`로 기본값 변경 가능.

`wedding/wedding_v2/`는 로컬 개발용 복사본(`../assets/`).