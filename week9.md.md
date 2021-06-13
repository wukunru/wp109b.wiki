## function
*xxx
```
// 第一種寫法，直接宣告函數
function sub(a,b) {         
  return a-b;
}

// 第二種寫法，將匿名函數指定給變數。
var add = function(a,b) {     
  return a+b;
}

console.log("add(3,5)=", add(3,5), " sub(7,2)=", sub(7,2));
-->
add(3,5)= 8  sub(7,2)= 5

```
## max(function)
```
function max(a,b) {
  if (a>b)
    return a;
  else
    return b;
}

var m = max(9,5);
console.log("max(9,5)="+m);
-->
max(9,5)=9
```
## 

