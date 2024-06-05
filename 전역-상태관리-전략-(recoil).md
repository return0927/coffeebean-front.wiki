우리 프로젝트에서는 전체 페이지에서의 상태 관리(state management)를 위해 [Recoil](https://recoiljs.org/) 이라는 패키지를 사용합니다.

전역 상태관리는 `useState` 를 전체 페이지로 확장한 개념이라고 생각하면 됩니다.


## 상태 관리 방법
```js
// src/pages/login/customer/index.jsx 

import loginState from '../../../state';  // TIP: 경로가 항상 바뀌니 자동완성으로 import 하기
import { useRecoilState } from 'recoil';

//...

const SignUpPage = () => {
  // ...
  const [ loginData, setLoginData ] = useRecoilState(loginState);

  const fetchServerData = async () => {
    const resp = await fetch(`/login/customer/`, {
      method: 'POST',
      body: ...,
    };


  fetchServerData();

  // ...
};

```
