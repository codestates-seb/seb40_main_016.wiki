# 📌 공통 컴포넌트 사용법
컴포넌트 파일 내의 주석으로 설명이 부족할 경우에 추가 작성합니다.

<br/>

## 📦 Container 컴포넌트

Container 컴포넌트는 총 두가지가 있습니다. (InnerContainer,OuterContainer)
각각의 컨테이너에 대한 설명은 컴포넌트 파일 내부에 주석으로 존재합니다.


이 둘을 페이지에서 직접 쓸때 아래와 같이 쓸 수 있습니다.
```js
import InnerContainer from "./components/InnerContainer/InnerContainer";
import OuterContainer from "./components/OuterContainer/OuterConainer";
import styled from "styled-components";

const AnonymousPage = styled.div`
  /* 예시용 익명의 페이지 */
  .bg-container {
    /* 개별 페이지용 스타일은 이렇게 먹일 수 있습니다. */
    background-color: var(--color-ivory);
  }
`;

function Page() {
  return (
    <AnonymousPage>
      <OuterContainer className="bg-container">
        <InnerContainer>
        </InnerContainer>
      </OuterContainer>
      <OuterContainer>
      </OuterContainer>
    </AnonymousPage>
  );
}

export default Page;

```
<img width="747" alt="컨테이너 컴포넌트 사용례" src="https://user-images.githubusercontent.com/63777183/201805668-943cfcff-78b1-4c83-b0d5-c52562900acb.png">


