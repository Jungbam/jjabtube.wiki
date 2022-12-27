<img src='https://user-images.githubusercontent.com/110656247/209607037-580bba4f-3ff0-424c-9626-b06f2c9999d4.png' height="300px" width="300px">
<img src='https://user-images.githubusercontent.com/110656247/209607040-8c4ebf69-e80d-4f68-930e-a0867b6eaf61.png' height="300px" width="300px">

소셜 로그인시 전달되는 인가 코드로 백엔드에서 카카오api를 요청해 받아온 사용자 정보를 DB에 넣어 회원가입을 시키고 JWT 토큰을 프론트로 반환할때 response에서는 제대로 전달되는 token이 프론트에서 cookie storage에 저장이 안되는 현상이 발생

해결
path라는 속성이 특정 경로에서만 쿠키를 활성화 시켜주기 때문에 지정된 login/kakao/ 하위 경로에서만 쿠키가 활성화 된다고 합니다. 받아온 토큰을 제대로 사용하기위해 `cookie.set("token", response.data.token, {path: "/"});` 으로 Path를 지정해 로그인 후 Intro(/) 페이지 에서부터 쿠키를 활성화 시켜주었습니다.

![Screen_Recording_2022-12-27_at_12_55_35_PM_AdobeExpress](https://user-images.githubusercontent.com/110656247/209608754-3dcb88aa-31ef-4fc0-b146-2fbd4bab4680.gif)
