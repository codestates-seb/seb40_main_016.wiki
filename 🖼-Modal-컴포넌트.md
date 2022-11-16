모달 커모넌트는 블러처리와 타이틀영역, 타이틀 영역 내부의 버튼 종류, 버튼 이벤트를 관리할 수 있습니다.


<br/>

**옵션:**
* maxWidth:Lsize에서 maxWidth로 들어가는 값입니다. (미작성시 640px)
* title: 모달창 헤더에 공통적으로 들어가는 제목부분 (미작성시 해당부분 생기지 않음)
* bg: 팝업창 배경에 생기는 까만 블러영역 (true시 closeBtn 배경에 생김)
* isOn/setIsOn: 사용하는 곳에서 관리하는 모달 on/off state와 set함수
* titleBtn: 타이틀 영역 우측에 생기는 버튼 종류("close" | "next" | "done" | "more" | "none")중에 하나를 골라야함
* onTitleBtnClick: 타이틀 영역 우측 버튼 누르면 실행될 함수

<br/>

**주의 사항:**
* bg가 true 일땐, close 버튼이 따로 생기지 않습니다. 때문에, 
`titleBtn="close", title="팝업제목"`을 만들어 close 버튼을 만들것을 추천드립니다.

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
      <Modal
        title="제목"
        maxWidth="700px"
        bg={true}
        isOn={isPopup}
        setIsOn={setIsPopup}
        onTitleBtnClick={onClick}
        titleBtn="close"
      >
        <p>내용</p>
      </Modal>
      <button onClick={popupHandler}>팝업</button>
    </>
  );
}
```
