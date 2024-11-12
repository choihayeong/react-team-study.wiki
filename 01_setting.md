## Setting

- vite로 설치

```bash
npm create vite@latest react-simte -- --template react
```

- sass 설치

```bash
npm i sass
```

- `react-router-dom` 설치

```bash
npm i react-router-dom
```

## 파일 구조 

- 다음과 같이 `scss`, `routes`, `components` 파일 생성 및 기존의 `index.css`, `App.css`는 `.scss`로 변경 후 `scss` 폴더로 이동

```
\(root)
└ src 📂
  └ assets 📂
  └ components 📂
  └ routes 📂
  └ scss 📂
```

## Routes

- `routes` 폴더 내 `Home.jsx`, `Subpage.jsx` 파일 생성

```jsx
const Home = () => {
  return <>Home</>
};

export default Home;
```

- routes를 이용하기 위해 `App.jsx`를 다음과 같이 수정

```jsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import Home from "./routes/Home";
import Subpage from "./routes/Subpage";

const routes = createBrowserRouter([
  {
    path: "/",
    element: <Home />
  },
  {
    path: "/subpage",
    element: <Subpage />
  },
]);

function App() {
  return (
    <RouterProvider router={routes} />
  )
}

export default App

```

- `<Link />`를 이용하여 페이지 이동을 할 수 있음

```jsx
import { Link } from "react-router-dom";

const Home = () => {
    return (
        <>
            <main>
                <h1>React Simte</h1>
                <Link to={`/subpage`}>Go to subpage &rarr;</Link>
            </main>
        </>
    );
};

export default Home;
```

## Components & Props

> 단순한 `<Button />` 컴포넌트 예시

- `components` 폴더 내 `Button.jsx` 파일 생성

```jsx
const Button = () => {
  return (
    <button type="button">버튼</button>
  )
};

export default Button;
```

- `Home.jsx`에서 다음과 같이 버튼 컴포넌트 렌더링
  * 버튼 컴포넌트 내 btntext는 컴포넌트의 props 속성으로 받게 된다.

```jsx
import { Link } from "react-router-dom";
import Button from "../components/Button";

const Home = () => {
    return (
        <>
            <main>
                <h1>React Simte</h1>
                <Button btntext={"시작"} />
            </main>
        </>
    );
};

export default Home;
```

- `Button.jsx`를 다음과 같이 쓰고 `console.log(props)`를 찍으면 콘솔에 `{btntext: '시작'}` 이 뜨는 걸 볼 수 있다.

```jsx
const Button = (props) => {
  console.log(props);

  return (
    <button type="button">버튼</button>
  )
};

export default Button;
```

- 다음과 같이 btntext 속성을 렌더링 하면 됨

```jsx
const Button = (props) => {
  const { btntext } = props;

  return (
    <button type="button">{btntext}</button>
  )
};

export default Button;
```

또는 다음과 같이 쓸 수도 있음

```jsx
const Button = ({ btntext }) => {
  return (
    <button type="button">{btntext}</button>
  )
};

export default Button;
```

- `import PropTypes` from "prop-types"를 임포트 하지 않으면 오류가 발생하게 된다. 임포트 후 다음과 같이 작성한다.

```jsx
import PropTypes from "prop-types";

const Button = ({ btntext }) => { 
  //...
}

Button.propTypes = {
    btntext: PropTypes.string.isRequired,
}

export default Button;
```