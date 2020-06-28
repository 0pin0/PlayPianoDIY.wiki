[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

***
# 目錄(彈奏DIY_編輯頁)

[UI 部份](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#ui-%E9%83%A8%E4%BB%BD) <BR>
編輯頁:左方，中間，右方，gm，設定 <br>
影片頁: 影片檔，youtube影片

[Code 部份](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81/_edit#code-%E9%83%A8%E4%BB%BD) <br>
db存檔，共通db流程，記錄存取db時間，顯示百分比 <br>
切換db位置，存取db介面 <br>
按鍵記錄，db暫存結構，讀取db <br>

PS:參考CodeDB截圖

<BR><BR>
***
# UI 部份
***

## 編輯頁

<details>
<summary>展開 第一層</summary>
<img width=600 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit2.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit3.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit4.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit_field.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit_gm.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit_gm2.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/edit_setting.PNG"> <BR>
</details>

## 編輯頁

<details>
<summary>展開 第一層</summary>
<img width=600 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/影片.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/影片2.PNG"> <BR>
</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
***



<BR><BR><BR><BR><BR>
***
# Code 部份
***
 

## db存檔

<details><summary>展開 第一層</summary>

<pre>
用輸入方式，作為存入db的key值。
db分為本地db，webdb。
排行榜只存第一名。排行資料包含玩家名/正確/miss/錯誤。
點擊目錄檔案鈕，會讀取webdb_分數。
完成遊戲時，會更新排行，存webdb，完成後呼叫StopPlay的後續流程。
</pre>

<details><summary>截圖</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks_取得輸入方式.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (1)_is存排db.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (2)dbkey_排.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (3)dbkey.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (4)_dbkey_分.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (5)_取得dbkey_分數_前.png"> <BR>

<details><summary>讀webdb_分數</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (6)_讀webdb_分數.png"> <BR>
</details>
<details><summary>讀入webdb_分數</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (7)_讀入webdb_分數.png"> <BR>
</details>
<details><summary>更新排行_讀取db後</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (8)_更新排行_讀取db後.png"> <BR>
</details>
<details><summary>存webdb_分數</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (9)_存webdb_分數.png"> <BR>
</details>
<details><summary>webdb存檔ok_分</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (10)webdb存檔ok_分.png"> <BR>
</details>
</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>

## 共通db流程

<details><summary>展開 第一層</summary>

<pre>
存檔轉換版本流程，
本地/webdb 存檔完成，
存取webdb的底層介面。
</pre>

<details><summary>截圖</summary>

<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (11)_click存檔轉換.png"> <BR>
存檔轉換版本 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (12)_存檔轉換版本.png"> <BR>
全部存檔ok <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (13)_全部存檔ok.png"> <BR>
db全部讀取ok <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (14)_db全部讀取ok.png"> <BR>
webdb_讀取ok <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (15)webdb_讀取ok.png"> <BR>
webdb_存入ok <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (16)_webdb_存入ok.png"> <BR>
存webdb欄位 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (17)_存webdb欄位.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>

## 記錄存取db時間，顯示百分比

<details><summary>展開 第一層</summary>

<pre>
記錄開始時間，已顯示總存取時間。
每一個欄位或parse，都計算一個進度，再配合總步驟，顯示百分比。
</pre>

<details><summary>截圖</summary>

存db時間 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (18)_存db時間.png"> <BR>
存db進 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (19)_存db進.png"> <BR>
刷_存db <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (20)刷_存db.png"> <BR>
add存db進 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (21)_add存db進.png"> <BR>
start存取DB進度 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (22)start存取DB進度.png"> <BR>
hide存取DB進度 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (23)_hide存取DB進度.png"> <BR>
isUseDB <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (24)isUseDB.png"> <BR>
存取db欄位數 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (25)_存取db欄位數.png"> <BR>
add讀db欄位數 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (26)_add讀db欄位數.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>

## 切換db位置，存取db介面

<details><summary>展開 第一層</summary>

<pre>
切換db位置，指向firebase的ai2共享db(只能存英文資料，即純文字); 金老師提供firebase db(可存中文字，即unicode)。
存檔流程: 使用db，記錄時間，記錄進度，serial按鍵記錄/其他資訊，記錄進度，存入db，刷新按鈕。
存檔欄位，包含-名稱，影片檔名，音樂檔名，web影片檔名，按鍵記錄，其他資訊，
web存檔完成: 在存檔進度到達max時觸發。
</pre>

<details><summary>截圖</summary>
db位置 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (27)_db位置.png"> <BR>
clickdb位置鈕 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (28)_clickdb位置鈕.png"> <BR>
設定db位置 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (29)_設定db位置.png"> <BR>
重置db <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (30)_重置db.png"> <BR>
click存檔鈕 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (31)_click存檔鈕.png"> <BR>
存入db <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (32)存入db.png"> <BR>
webdb錯誤 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (33)_webdb錯誤.png"> <BR>
click上傳鈕 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (34)_click上傳鈕.png"> <BR>
存入webdb <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (35)_存入webdb.png"> <BR>
webdb存檔完成_歌曲 <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (36)_webdb存檔完成_歌曲.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>

## 按鍵記錄，db暫存結構，讀取db

<details><summary>展開 第一層</summary>

<pre>
存入/取出 按鍵記錄的文字資料。
db資料暫存的結構。
讀取db流程
</pre>

<details><summary>截圖</summary>

db的按鈕記錄 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (39)_db的按鈕記錄.png"> <BR>
設定_db的按鍵記錄 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (37)設定_db的按鍵記錄.png"> <BR>
click讀出按鈕記錄 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (38)_click讀出按鈕記錄.png"> <BR>
***
目錄的名稱list <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (40)_目錄的名稱list.png"> <BR>
wb影檔名list <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (41)wb影檔名list.png"> <BR>
影檔名list <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (42)影檔名list.png"> <BR>
音樂檔名list <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (43)_音樂檔名list.png"> <BR>
變_檔案資訊list <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (44)_變_檔案資訊list.png"> <BR>
初始_檔案列表元件 <br>
***
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (45)_初始_檔案列表元件.png"> <BR>
讀db_目錄 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (46)_讀db_目錄.png"> <BR>
變_最後讀檔 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (47)_變_最後讀檔.png"> <BR>
按讀檔鈕 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (48)_按讀檔鈕.png"> <BR>
按下_讀檔鈕 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (49)_按下_讀檔鈕.png"> <BR>
讀取db <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (50)_讀取db.png"> <BR>
按鈕_下載 <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (51)_按鈕_下載.png"> <BR>
讀入webdb <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (52)_讀入webdb.png"> <BR>
讀入webdb_歌曲webdb <br>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (53)_讀入webdb_歌曲webdb.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>



<BR><BR>
***
[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

## END
