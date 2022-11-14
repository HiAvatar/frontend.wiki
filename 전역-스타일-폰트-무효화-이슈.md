# 1️⃣ 어쩌다 버그를 마주했는가

`Pretendard Variable` 폰트를 cdn 방식으로 전역 스타일로 적용해서 사용하던 중 `reset-css`를 cdn 방식으로 적용했더니 갑자기 `font-family`가 적용되지 않는 문제가 발생했다

# 2️⃣ 원인은 무엇인가

3번의 시행착오를 통해 `reset-css`가 전역 스타일로 적용해두었던 `font-family` 속성을 무효화시키는 것임을 알 수 있었다

# 3️⃣ 어떤 시도를 해보았나
단순히 `index.html` 파일의 `link` 순서를 바꾸어보았지만 여전히 적용되지 않았다.
하지만 전역 스타일로 적용되지 않던 `font-family` 속성을 각 컴포넌트 폴더의 `style.ts`에 명시적으로 작성해주면 `font-family`가 잘 적용되는 것을 발견했고 이를 통해 `reset-css`가 전역 스타일 적용을 무효화 시킨다는 것을 알게되었다.

# 4️⃣ 최종 해결 방법

- `styled-reset`패키지를 설치하고 `createGlobalStyle`에 `reset`속성과 직접 설정한 전역 스타일 css 코드를 합쳐주었더니 폰트 적용 문제가 잘 해결되었다👍