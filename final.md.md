## 留言板
參考資料:https://ithelp.ithome.com.tw/articles/10236775
## 功能
```
輸入文字後按提交 會顯示文字內容和送出時間
```
## 技巧
```
通過獲取input的輸入焦點事件抓取內容，傳遞給留言板的div來展示。

<body>
	<div class="content">
        <div class="title">你的留言</div>
        <div class="message_box" id="messageBox"></div>
        <div><input id="myInput" type="text" placeholder="輸入你的留言"><button id="doPost">提交</button></div>
    </div>
</body>
```
## 想改善的點
```
讓版面不要那麼樸素,例如增加背景圖片或音樂
```