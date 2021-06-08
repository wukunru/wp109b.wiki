# 第三週筆記



## Selectors:
  
  ## 標記()--> tag:
```css

    p {
      text-align: center;
      color: red;
    }
```
  
  ## 比對(#)--> ip:
```css
    #para1 {
      text-align: center;
      color: red;
    }
  ```
 ## 不唯一鎖定(.)--> class:
```css
    .center {
      text-align: center;
      color: red;
    }
```
## CSS Group
```css
    h1, h2, p {
  text-align: center;
  color: red;
}
```
## 註解
```css
(/*......*/)
   html
(<!--..........-->)
```
## 顏色
```css
(背景)<h1 style="background-color:Tomato;">Tomato</h1>
(沒有背景)<h1 style="color:Tomato;">Tomato</h1>
(邊框顏色)<h1 style="border:2px solid Tomato;">Hello World</h1>
```
## 背景
```css
(圖片 透明度)div {
  background-color: green;
  opacity: 0.3;
}
(圖片 影像)body {
  background-image: url("paper.gif");
}
  [只有X軸重複]body {
    background-image: url("gradient_bg.png");
    background-repeat: repeat-x;
  }
  [不會重複]body {
    background-image: url("img_tree.png");
    background-repeat: no-repeat;
  }
```
## 邊界
```css
(樣式)
p.dotted {border-style: dotted;}
p.dashed {border-style: dashed;}
p.solid {border-style: solid;}
p.double {border-style: double;}
p.groove {border-style: groove;}
p.ridge {border-style: ridge;}
p.inset {border-style: inset;}
p.outset {border-style: outset;}
p.none {border-style: none;}
p.hidden {border-style: hidden;}
p.mix {border-style: dotted dashed solid double;}

(寬度)

p.one {
  border-style: solid;
  border-width: 5px;
}

p.two {
  border-style: solid;
  border-width: medium;
}

p.three {
  border-style: dotted;
  border-width: 2px;
}

p.four {
  border-style: dotted;
  border-width: thick;
}
```

## 文字
```css
  [顏色]body {
    color: blue;
  }

  h1 {
    color: green;
  }

  [左右對齊]h1 {
    text-align: center;
  }-->至中

  h2 {
    text-align: left;
  }-->向左

  h3 {
    text-align: right;
  }-->向右

  [大小寫]p.uppercase {
    text-transform: uppercase;
  }-->全大寫

  p.lowercase {
    text-transform: lowercase;
  }-->全小寫

  p.capitalize {
    text-transform: capitalize;
  }-->開頭字母大寫

  [段落空格]p {
    text-indent: 50px;
  }

  [文字距離]h1 {
    letter-spacing: 3px;
  }

  h2 {
  letter-spacing: -3px;
  }

  [文字陰影]h1 {
    text-shadow: 2px 2px;
  }
```
## 字形
```css
.p1 {
  font-family: "Times New Roman", Times, serif;
}

.p2 {
  font-family: Arial, Helvetica, sans-serif;
}

.p3 {
  font-family: "Lucida Console", "Courier New", monospace;
}

```
## 特殊符號
```css
<!DOCTYPE html>
<html>
<head>
<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>

<i class="fas fa-cloud"></i>
<i class="fas fa-heart"></i>
<i class="fas fa-car"></i>
<i class="fas fa-file"></i>
<i class="fas fa-bars"></i>

</body>
</html>
```
## 連結
```css
(顏色變化)/* unvisited link */
a:link {
  color: red;
}

/* visited link */
a:visited {
  color: green;
}

/* mouse over link */
a:hover {
  color: hotpink;
}

/* selected link */
a:active {
  color: blue;
}
```
## 列表
```css
(Unordered)--> <ul>

(Oldered)--> <ol>

(背景顏色)ul {
  list-style-image: url('sqpurple.gif');
}
```
## 表格格式化
```css
(表格邊框)table, th, td {
  border: 1px solid black;
}

(全寬表)table {
  width: 100%;
}

(折疊表格邊框)table {
  border-collapse: collapse;
}

```
## 位置屬性
```css
(位置：靜態)div.static {
  position: static;
  border: 3px solid #73AD21;
}

(位置：相對)div.relative {
  position: relative;
  left: 30px;
  border: 3px solid #73AD21;
}

(位置：固定)div.fixed {
  position: fixed;
  bottom: 0;
  right: 0;
  width: 300px;
  border: 3px solid #73AD21;
}

(位置：絕對)div.relative {
  position: relative;
  width: 400px;
  height: 200px;
  border: 3px solid #73AD21;
}

div.absolute {
  position: absolute;
  top: 80px;
  right: 0;
  width: 200px;
  height: 100px;
  border: 3px solid #73AD21;
}
```
## 溢出
```css
(溢出：可見)div {
  width: 200px;
  height: 50px;
  background-color: #eee;
  overflow: visible;
}

(溢出：隱藏)div {
  overflow: hidden;
}

(溢出：滾動)div {
  overflow: scroll;
}

(溢出：自動)div {
  overflow: auto;
}
```
## 組合器
```css
後代選擇器（空格）
div p {
  background-color: yellow;
}

子選擇器 (>)
div > p {
  background-color: yellow;
}

相鄰兄弟選擇器 (+)
div + p {
  background-color: yellow;
}

一般同級選擇器 (~)
div ~ p {
  background-color: yellow;
}
```

























