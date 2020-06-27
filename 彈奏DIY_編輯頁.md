[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

***
# 目錄

[UI 部份](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#ui-%E9%83%A8%E4%BB%BD) <BR>
編輯頁:左方，中間，右方，gm，設定 <br>
影片頁: 影片檔，youtube影片

[Code 部份](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81/_edit#code-%E9%83%A8%E4%BB%BD) <>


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

## sub

<details><summary>展開 第一層</summary>

<pre>
</pre>

<details><summary>截圖</summary>

<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (18)_存db時間.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (19)_存db進.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (20)刷_存db.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (21)_add存db進.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (22)start存取DB進度.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (23)_hide存取DB進度.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (24)isUseDB.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (25)_存取db欄位數.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (26)_add讀db欄位數.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>

## sub

<details><summary>展開 第一層</summary>

<pre>
</pre>

<details><summary>截圖</summary>

<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (27)_db位置.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (28)_clickdb位置鈕.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (29)_設定db位置.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (30)_重置db.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (31)_click存檔鈕.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (32)存入db.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (33)_webdb錯誤.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (34)_click上傳鈕.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (35)_存入webdb.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (36)_webdb存檔完成_歌曲.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>

## sub

<details><summary>展開 第一層</summary>

<pre>
</pre>

<details><summary>截圖</summary>

<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (37)設定_db的按鍵記錄.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (38)_click讀出按鈕記錄.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (39)_db的按鈕記錄.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (40)_目錄的名稱list.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (41)wb影檔名list.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (42)影檔名list.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (43)_音樂檔名list.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (44)_變_檔案資訊list.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (45)_初始_檔案列表元件.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (46)_讀db_目錄.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (47)_變_最後讀檔.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (48)_按讀檔鈕.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (49)_按下_讀檔鈕.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (50)_讀取db.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (51)_按鈕_下載.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (52)_讀入webdb.png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeDB/blocks (53)_讀入webdb_歌曲webdb.png"> <BR>

</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%B7%A8%E8%BC%AF%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>



<BR><BR>
***
[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

## END
