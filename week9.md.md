## function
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
## sum(function)
```
function sum(n) {
  var i=1, s=0;
  while (i<=n) {
    s = s+i;
    console.log('i=', i, 's=', s)
    i = i+1;
  }
  return s;
}

var s5=sum(5)
console.log('sum(5)='+s5)
-->
i= 1 s= 1
i= 2 s= 3 
i= 3 s= 6 
i= 4 s= 10
i= 5 s= 15
sum(5)=15
```
## modify(function)
```
function modify(num, array) {
  num = num + 1;
  array[0] = array[0] + 1;    
}

var n=3, a=[3,2,1];

modify(n, a);

console.log("n=", n, " a=", a);
-->
n= 3  a= [ 4, 2, 1 ]
```
## fptr
```
function sub(a,b) {         
  return a-b;
}

function f5(f, a) {
  return f(a, 5);
}

console.log("sub(8,5)="+sub(8, 5));
console.log("f5(sub,8)="+f5(sub,8));
-->
sub(8,5)=3
f5(sub,8)=3
```
## 微積分
```
function df(f, x) {
  var dx = 0.001;
  var dy = f(x+dx) - f(x);
  return dy/dx;
}

function square(x) {
  return x*x;
}

console.log('df(x^2,2)='+df(square, 2));
console.log('df(x^2,2)='+df(function(x){ return x*x; }, 2));
console.log('df(sin(x),pi/4)='+df(Math.sin, 3.14159/4)); 
-->
df(x^2,2)=4.000999999999699
df(x^2,2)=4.000999999999699       
df(sin(x),pi/4)=0.7067535793015001
```
## 微積分(integral)
```
function integral(f, a, b) {
  var dx = 0.001;
  var area = 0.0;
  for (var x=a; x<b; x=x+dx) {
    area = area + f(x)*dx;
  }
  return area;
}

function square(x) {
  return x*x;
}

console.log('integral(x^2,0,1)='+integral(square,0,1));
console.log('integral(sin(x),0,pi)='+integral(Math.sin,0,3.14159));
-->
integral(x^2,0,1)=0.33283350000000095
integral(sin(x),0,pi)=1.9999999540411524
```