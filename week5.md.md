令JavaScript can change HTML content = demo
```JS
1. document.getElementById("demo")
--> <p id="demo">JavaScript can change HTML content.</p>
2. document.getElementById("demo").innerHTML
--> "JavaScript can change HTML content."
3. document.getElementById("demo").innerHTML = "Hello!"
--> "Hello!"
4. document.getElementById("demo").innerHTML = "<a href="http://tw.youtube.com>"Youtube<a/>
--> "<a href="http://tw.youtube.com>"Youtube<a/> (超連結)
```
* [範例](file:///C:/code/wp109b/week5/jsHello.html.md)
