## 02_setting : questions, result

- `/src/routes` 에 `TestPage.jsx`, `TestResult.jsx` 추가 

  * 여기서 질문의 인덱스(`qIdx`) 값을 제어하는데 `useState()`사용

```jsx
import { useState } from "./react";

const TestPage = () => {
  const [qIdx, setIdx] = useState(0);

  return (
    <section id="qna" className="qna">

    </section>
  );
};

export default TestPage;
```

```jsx
const TestResult = () => {
  return (
    <section id="result" className="result">
      <h2>Test Result</h2>
    </section>
  );
};

export default TestResult;
```

- 페이지의 route가 바뀌므로 `/src/App.jsx`를 다음과 같이 수정

```jsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import Home from "./routes/Home";
import TestPage from "./routes/TestPage"; // 추가
import TestResult from "./routes/TestResult"; // 추가

const routes = createBrowserRouter([
  {
    path: "/",
    element: <Home />
  },
  {
    path: "/test-page",
    element: <TestPage />
  },
  {
    path: "/test-result",
    element: <TestResult />
  }
]);

//...
```

- `/src/routes/Home.jsx` 다음과 같이 수정

```jsx
import Button from "../components/Button";
import { useNavigate } from "react-router-dom";

const Home = () => {
  let navigate = useNavigate();

  return(
    <>
      <main className="main">
        <h1>Simple MBTI Test</h1>
        <Button btntext={`시작하기`} onClickEvent={() => navigate(`/test-page`)} />
      </main>
    </>
  );
};
```

### `QnaItem` 컴포넌트 반복

- `/src/components/QnaItem.jsx` 파일 생성

  * 같은 형태에서 질문과 답변 버튼의 내용만 달라지므로 컴포넌트화 한다.

  * 더미 데이터 구조
  ```jsx
  const qnaList = [
    {
      q: "질문이 들어갑니다.",
      a: [
        {
          answer: "a) 질문에 대한 답변이 하나 들어갑니다.",
          type: ["E"]
        },
        {
          answer: "b) 질문에 대한 다른 답변이 하나 들어갑니다.",
          type: ["I"]
        },
      ]
    }
  ];
  ```

```jsx
import PropTypes from "prop-types";
import Button from "./Button";

const QnaItem = (props) => {
    const { question, answers, handleQuestion } = props;

    return (
        <div className="qna__item">
            <div className="qna__question">
                {question}
            </div>
            <div className="qna__answers">
                {answers.map((item, index) => <Button key={index} text={item.answer} onClickEvent={handleQuestion} />)}
            </div>
        </div>
    )
};

QnaItem.propTypes = {
    question: PropTypes.string.isRequired,
    answers: PropTypes.array.isRequired,
    handleQuestion: PropTypes.func,
};

export default QnaItem;
```

- `/src/routes/TestPage.jsx`에 `<QnaItem />` 컴포넌트 렌더링해줌.

  * 더미 데이터(`qnaList`)도 같이 존재해야함.

  * `getQuestionIdx()` 함수로 다음 질문으로 넘어가는 동작을 추가

```jsx
import { useState } from "react";
import QnaItem from "../components/QnaItem";

const TestPage = () => {
  const qnaList = [
    {
      q: "질문이 들어갑니다.",
      a: [
        {
          answer: "a) 질문에 대한 답변이 하나 들어갑니다.",
          type: ["E"]
        },
        {
          answer: "b) 질문에 대한 다른 답변이 하나 들어갑니다.",
          type: ["I"]
        },
      ]
    }
  ];

  const [qIdx, setIdx] = useState(0);

  const getQuestionIdx = () => {
    setIdx(qIdx + 1);
  };

  return (
        <section id="qna" className="qna">
            <QnaItem question={qnaList[qIdx].q} answers={qnaList[qIdx].a} handleQuestion={getQuestionIdx} />
        </section>
  )
};

export default TestPage;
```


- 계속 질문을 넘어가다보면 마지막 질문 이후 버튼을 누르게 되면 페이지 오류가 발생함.

  * `qIdx + 1`의 값이 qnaList.length 랑 같아지면 test-result 페이지로 가도록 해줌

```jsx
import { useNavigate } from "react-router-dom"; // 임포트

const TestPage = () => {
  let navigate = useNavigate(); // 추가

  const getQuestionIdx = () => {
    if (qIdx + 1 === qnaList.length) {
      navigate('/test-result');
    } else {
      setIdx(qIdx + 1);
    }
  };

  return (
    //...
  );
};

export default TestPage;
```
