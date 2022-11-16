모달 커모넌트는 크게 두 타입으로 나뉩니다.
1. 배경 블러처리❌ + 배경에 close버튼 생기는 타입
2. 배경 블러처리⭕️ + 모달 창 안에 close버튼이 생기는 타입
<img width="300" alt="스크린샷 2022-11-15 오후 5 27 00" src="https://user-images.githubusercontent.com/63777183/201868287-c1a8e2e8-e31c-41a4-bda2-48b01fc60c38.png">
<img width="300" alt="스크린샷 2022-11-15 오후 5 27 12" src="https://user-images.githubusercontent.com/63777183/201868293-ccad26d2-231f-4df7-b702-480faf41c0ef.png">


<br/>

**옵션:**
* maxWidth:Lsize에서 maxWidth로 들어가는 값입니다. (미작성시 640px)
* title: 모달창 헤더에 공통적으로 들어가는 제목부분 (미작성시 해당부분 생기지 않음)
* bg: 팝업창 배경에 생기는 까만 블러영역 (true시 closeBtn 배경에 생김, false시 closeBtn 타이틀영역에 생김)
* isOn/setIsOn: 사용하는 곳에서 관리하는 모달 on/off state와 set함수

<br/>

**주의 사항:**
* bg가 false 일땐, 반드시 title이 존재해야합니다.(안그럼 close 버튼이 없습니다.)
* bg가 true 일땐, title이 존재하지 않아도 됩니다.

<br/>

**사용예시:**

```js
import Modal from "./components/Modal/Modal";
import React, { useState } from "react";

function Page() {
  const [isPopup, setIsPopup] = useState<boolean>(false);
  const popupHandler = (event: React.MouseEvent<HTMLButtonElement>) => {
    event.preventDefault();
    setIsPopup(!isPopup);
  };

  return (
    <>
      <Modal title="제목" bg={true} isOn={isPopup} setIsOn={setIsPopup}>
        <p>내용</p>
      </Modal>
      <button onClick={popupHandler}>팝업</button>
    </>
  );
}
```
