# folder 구조 컨벤션

## 작성 방식

### 최상위
- 도메인 별로 작성합니다(page 단위)
- component 폴더에 도메인별로 폴더를 생성하고 해당폴더에서 작업합니다

### 도메인
- 각 도메인 별로 컴포넌트를 임의로 분리하여 폴더화 합니다
- 폴더 내부에 ui, test, container, hook, storybook, css 파일을 모두 포함합니다
- 만약 같은 폴더 내에서 분리가 필요할경우, 해당 폴더내부에서 다른 폴더를 만들어 작업하면 됩니다
- 도메인 폴더는 소문자로 구성해주세요
- 도메인 폴더내의 컴포넌트 폴더와 파일은 첫글자를 대문자로 작성해 주세요

### 공통 컴포넌트
- 공통으로 사용하게될 컴포넌트는 공통으로 사용할 단위의 상위 폴더에서 관리합니다.
- 도메인 폴더에서 사용하는경우 최상위 common 폴더에서 관리하고, 같은 도메인 내에서 사용하는경우 해당 도메인내의 common 에서 사용합니다

## 파일 별 설명
- ui파일 : 입력값에 따라 ui 만 보여주는 순수함수의 형태로 구성하여 storybook을 구성하기 쉽도록 해주세요
- test 파일 : 테스트 코드를 포함합니다
- container 파일: ui 파일과 hook을 연결하는 파일입니다
- hook 파일 : 해당 컴포넌트에서 사용하는 hook, 함수등을 정의합니다
- css 파일 : styled-component 컴포넌트를 export 합니다
- storybook 파일 : ui 컴포넌트에 따른 story를 작성합니다.

## 예시(main,shop,my 도메인존재)

```
- components
-- main
--- Banner
---- Banner.tsx
---- Banner.styles.ts
---- Banner.test.tsx
---- BannerHook.tsx
---- Banner.stories.tsx
---- BannerContainer.tsx
--- Bestmenu
---- Bestmenu.tsx
---- Bestmenu.styles.ts
---- Bestmenu.test.tsx
---- BestmenuHook.tsx
---- Bestmenu.stories.tsx
---- BestmenuContainer.tsx

## 기타
- 컴포넌트는 가능한 작은단위로 나누어서 사용해주세요
- 필요에 따라 ui 컴포넌트도 상태를 보유할수 있습니다.(사용자 버튼클릭 상태 등) 다만 가능한 외부에서 상태를 관리하도록 해주세요

## 레퍼런스

-[github 예시 저장소(참고만 해주세요)](https://github.com/puki4416/quizApp)


