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
## Pseudo-elements
```css
(Syntax)selector::pseudo-element {
  property: value;
}

(first-line)p::first-line {
  color: #ff0000;
  font-variant: small-caps;
}

(first-letter)p::first-letter {
  color: #ff0000;
  font-size: xx-large;
}
```
## 透明度
```css
(透明圖片)img {
  opacity: 0.5;
}

(透明懸停效果)img {
  opacity: 0.5;
}

img:hover {
  opacity: 1.0;
}

(透明框中的文本)
<html>
<head>
<style>
div.background {
  background: url(klematis.jpg) repeat;
  border: 1px solid black;
}

div.transbox {
  margin: 10px;
  background-color: #ffffff;
  border: 1px solid black;
  opacity: 0.6;
}

div.transbox p {
  margin: 1%;
  font-weight: bold;
  color: #000000;
}
</style>
</head>
<body>

<div class="background">
  <div class="transbox">
    <p>This is some text that is placed in the transparent box.</p>
  </div>
</div>

</body>
</html>
```





