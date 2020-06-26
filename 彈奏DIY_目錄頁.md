[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)



<BR><BR>
***
# UI 部份
***

## 讀取畫面

<details>
<summary>展開</summary>
<img width=600 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/load2.PNG">
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/load.PNG">
</details>


## 在目錄頁顯示log

<details>
<summary>展開</summary>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/log.PNG">
</details>

## 目錄頁

<details>
<summary>展開</summary>
<img width=600 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/menu.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/menu2.PNG">
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/menu3.PNG">
</details>



<BR><BR><BR><BR><BR>
***
# Code 部份
***
 

## 目錄頁的檔案按鈕

<pre>
切換到目錄頁時，會讀取目錄頁需要的db資料(歌曲檔名/長度/按鍵數)，再刷新檔案清單元件，
    接著停止播放歌曲，並處理自動重玩流程。
檔案按鈕列表，會顯示歌曲資料，目前選擇/上次播放歌曲。
</pre>

<details><summary>變_目檔</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/變_目檔L_blocks.png"> <BR>
</details>
<details><summary>刷_目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/刷_目blocks (1).png"> <BR>
</details>
<details><summary>刷_目檔列</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/刷_目檔列_blocks (2).png"> <BR>
</details>
<details><summary>刷_目檔</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/刷_目檔_blocks (3).png"> <BR>
</details>

<pre>
點擊檔案鈕時，會在右方顯示影片/名稱/長度/按鍵數/排行。
</pre>

<details><summary>OnClick目檔</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/OnClick目檔_blocks (4).png"> <BR>
</details>
<details><summary>OnTimer_播影目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/OnTimer_播影目_blocks (5).png"> <BR>
</details>
<details><summary>刷新_目前檔案資訊 of目錄頁</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/刷_目檔目_blocks (6).png"> <BR>
</details>


## 播放

<pre>
點擊歌曲鈕會預覽內容，試聽歌曲，更新排行。
試聽前要先停播歌曲。
</pre>

<details><summary>Play歌目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/Play歌目_blocks (7).png"> <BR>
</details>
<details><summary>Stop歌目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/Stop歌目_blocks (8).png"> <BR>
</details>
<details><summary>更_排_目檔</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/更_排_目檔_blocks (9).png"> <BR>
</details>
<details><summary>變_上次讀格</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/變_上次讀格_blocks (10).png"> <BR>
</details>
<details><summary>變_讀_目播</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/變_讀_目播_blocks (11).png"> <BR>
</details>

## 選定歌曲，進行遊戲

<pre>
點擊歌曲鈕會預覽內容，試聽歌曲，更新排行。
試聽前要先停播歌曲。
</pre>

<details><summary>按鈕_播目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_播目_blocks (12).png"> <BR>
</details>
<details><summary>on播_目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/on播_目_blocks (13).png"> <BR>
</details>
<details><summary>on播2_目</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/on播2_目_blocks (14).png"> <BR>
</details>


## 編輯選擇歌曲

<pre>
點擊歌曲鈕選擇歌曲後，按編輯鈕編輯。
    會先停播歌曲，再切換到edit頁，再刷新edit頁。
(停用)在編輯頁，按播放鈕進行遊戲。
在編輯頁，按結束編輯鈕返回目錄。
    會切換到menu頁，再刷新menu頁。
</pre>

<details><summary>展開</summary>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_編輯_目_blocks (15).png"> <BR>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_播e_blocks (16).png"> <BR>
<img  src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_結edit_blocks (17).png"> <BR>
</details>


## 中止播放

<pre>
在播放頁按停止鈕停播，要show讀取頁，
再計時1秒後執行上傳分數，
當存入db完成時，關讀取頁，顯示目錄頁。
</pre>


<details>
<summary>展開</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/變_等存排_blocks (18).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_中止_播_blocks (19).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/On_停播_t_blocks (20).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/On停播_db_blocks (21).png"> <BR>
</details>

## 捲動檔案清單

<pre>
用list管理檔案鈕
</pre>

<details>
<summary>展開</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_檔目_blocks (22).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/變_捲_檔列_blocks (23).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/slider_檔列_位_blocks (24).png"> <BR>
</details>

## 播放

<pre>
在目錄頁播放/停止，3種檔案。
切換load頁，並計時後執行讀取。
</pre>

<details>
<summary>展開</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/play_音目_blocks (25).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/stop_音目_blocks (26).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/播_影目_blocks (27).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/stop_影目_blocks (28).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/播_w影目_blocks (29).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/Stop_w影_blocks (30).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/OnTimer讀_blocks (31).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/ToLoad_blocks (32).png"> <BR>
</details>

## 自動重播

<pre>
在正常播放完畢時，計時3秒執行播放。 <br>
播放頁按中止播放，不會重播。 <br>
</pre>

<details>
<summary>展開</summary>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/變_要自重_blocks (33).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/按鈕_設_blocks (34).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/OnTimer_自動_blocks (35).png"> <BR>
<img src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/CodeMenu/Do自動_blocks (36).png"> <BR>
</details>


<BR><BR><BR><BR><BR>
***
[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

## END
