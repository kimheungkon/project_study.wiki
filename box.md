## width

* width는 가로값을 말한다.

* "width:값;" 으로 적는다.

* auto

 > 가로의 크기를 안정해 주면 auto로 정해진다.

 > auto값은 내 부모만큼의 크기를 이야기 한다.

 > ex) html>body>div>width="auto" 일때. div의 부모는 body, body의 부모는 html, 
 > html의 부모는 브라우저임으로 결국 width는 브라우저 값으로 가져간다.

* "min-width:00px;"

 > 가로의 길이가 줄어 들수 있지만 00px이하로는 줄어 들지 않는다.

* "max-width:00px;"

 > 00px 이상으로는 늘어나지 않지만 00px이하로는 줄어 들 수 있다.


## height

* heigth는 세로 값을 말한다.

* "heigth:값;" 으로 적는다.

* auto

 > 세로의 크기를 안정해 주면 auto로 정해진다.

 > auto값은 컨텐츠의 크기를 이야기 한다.

* "min-height:00px;"

 > 컨텐츠가 아무리 없어도 00px를 기본으로 가지고 있고, 컨텐츠가 더 많아서 00px보다 더 길어지면 세로의 길이도 같이 늘어난다.

* "max-height:00px;"

 > 컨텐츠가 아무리 많아도 00px 이상으로는 늘어나지 않지만 컨텐츠가 00px보다 없으면 세로의 길이는 줄어든다.

* 근거에 의해서 작성해야 함으로 window는 값이 정해져 있지만 html, body, body의 하위태그는 
  height의 값이 정해져 있지 않기 때문에 body태그의 하위태그의 어미는 body값, body의 값의 어미는
  html값, html의 값의 어미는 window이다.


## padding

* padding은 안쪽여백을 이야기 한다.

 > 공간 픽셀만큼 벌어진.

* "padding:값;" 으로 적는다.

 > auto값 없다.

### padding의 종류

1.padding-top = 윗쪽 테두리 안쪽 여백

2.padding-right = 오른쪽 테두리 안쪽 여백

3.padding-bottom = 아랫쪽 테두리 안쪽 여백

4.padding-left = 왼쪽 테두리 안쪽 여백