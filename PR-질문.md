


📌 질문 1--------------------------------------------------------
![화면 기록 2021-04-30 오후 6 54 44 mov](https://user-images.githubusercontent.com/71919983/116682019-b048cd00-a9e8-11eb-8baa-a9d5aaa30a61.gif)


**<HeaderLeft> 구현 중 이벤트 동작유지가 왜 안되는지 궁금합니다.**

**공부한 지식**
`OnMouseOver,Out`: 이벤트 동작 시 자식까지 영향 
`OnMouseLeave,Enter`: 이벤트 동작 시 자기 자신한테만 

**문제상황**
<Span> 안에 <HeaderDrop> 을 자식으로 넣고 마우스 호버 이벤트를 넣었는데 
Span에 MouseOver를하면 자식인 HeaderDrop에 Mouse가 올라갈 때도 displayDrop이벤트가 유지되어야 한다고 생각하는데 onMouseOver, onMouseEnter두가지를 다 w적용해보아도 마우스가 HeaderDrop으로 내려갔을 때 displyDrop이벤트가 풀리는 점이 의문이었습니다.

[HeaderLeft코드링크](https://github.com/jihye-woo/sidedish/blob/dev-FE/frontend/src/components/molecules/HeaderLeft/index.jsx)

📌 질문 2--------------------------------------------------------

![화면 기록 2021-04-30 오후 7 14 00 mov](https://user-images.githubusercontent.com/71919983/116681972-9e672a00-a9e8-11eb-9f77-11d56893f9fa.gif)

Details(모달창)의 Carousel 이벤트 구현 시 캐로셀이 끝나면 Home의 data가 리렌더링되며 모달창이 꺼지는 문제가 있습니다. 

