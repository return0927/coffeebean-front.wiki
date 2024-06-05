우리 프로젝트에서는 전체 페이지에서의 상태 관리(state management)를 위해 [Recoil](https://recoiljs.org/) 이라는 패키지를 사용합니다.

전역 상태관리는 `useState` 를 전체 페이지로 확장한 개념이라고 생각하면 됩니다.


## 상태 관리 방법

### 상태를 받아오는 방법
```js
import loginState from '../../../state';  // TIP: 경로가 항상 바뀌니 자동완성으로 import 하기
import { useRecoilState } from 'recoil';

const [ loginData, setLoginData ] = useRecoilState(loginState);

// 로그인 되지 않았을 때
loginData.loggedIn === false


// 로그인된 상태 (소비자)
loginData.loggedIn === true
loginData.accountType === 'CUSTOMER'
loginData.token !== undefined
loginData.meta.name === '성 이름'

// 로그인된 상태 (판매자)
loginData.loggedIn === true
loginData.accountType === 'PRODUCER'
loginData.token !== undefined
loginData.meta.name === '상호명'

```

### 상태를 업데이트하는 방법 (참고용)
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
    });
    const data = await data.json();

    if (data.error) { /* handle error */ }
    else {
      const { token, firstName, lastName } = data;
      const tokenString = token.token;

      setLoginData((old) => return {
        ...old,  // 기존에 갖고 있던 값들 중 아래에서 지정하지 않은 값은 그대로 가져갑니다
        loggedIn: true,  // 여기부터는 새로운 데이터를 밀어넣습니다
        token: tokenString,
        meta: { name: `${firstName} ${lastName}` }
      });
    }


  };


  fetchServerData();

  // ...
};

```
