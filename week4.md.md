## 浮動
```css
(浮動：右)img {
  float: right;
}

(浮動：左)img {
  float: left;
}

(無浮動)img {
  float: none;
}

(彼此相鄰浮動)div {
  float: left;
  padding: 15px;
}

.div1 {
  background: red;
}

.div2 {
  background: yellow;
}

.div3 {
  background: green;
}
```
## 清晰
```css
div {
  clear: left;
}
```
## inline-block
```css
span.a {
  display: inline; /* the default for span */
  width: 100px;
  height: 100px;
  padding: 5px;
  border: 1px solid blue;
  background-color: yellow;
}

span.b {
  display: inline-block;
  width: 100px;
  height: 100px;
  padding: 5px;
  border: 1px solid blue;
  background-color: yellow;
}

span.c {
  display: block;
  width: 100px;
  height: 100px;
  padding: 5px;
  border: 1px solid blue;
  background-color: yellow;
}
```
## Pseudo-classes
```css
(句法)
selector:pseudo-class {
  property: value;
}

(Anchor Pseudo-classes)
/* unvisited link */
a:link {
  color: #FF0000;
}

/* visited link */
a:visited {
  color: #00FF00;
}

/* mouse over link */
a:hover {
  color: #FF00FF;
}

/* selected link */
a:active {
  color: #0000FF;
}
(Hover on <div>)div:hover {
  background-color: blue;
}
```

