[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

***
# 目錄

[UI 部份](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#ui-%E9%83%A8%E4%BB%BD) <BR>
編輯頁:左方，中間，右方，gm，設定 <br>
影片頁: 影片檔，youtube影片

[Code 部份](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#code-%E9%83%A8%E4%BB%BD) <BR>
目錄頁的檔案按鈕, 捲動檔案清單 <BR>
點擊檔案鈕，預覽播放歌曲。預覽播放歌曲 <BR>
選定歌曲，進行遊戲 <BR>
中止遊戲，返回目錄 <BR>
編輯選擇歌曲 <BR>
切換load頁 <BR>
自動重播 <BR>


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
<img width=600 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/影片.PNG"> <BR>
<img width=200 src="https://github.com/0pin0/PlayPianoDIY/blob/master/UploadPic/影片2.PNG"> <BR>
</details>

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
***



<BR><BR><BR><BR><BR>
***
# Code 部份
***
 

## 目錄頁的檔案按鈕

<details><summary>展開 第一層</summary>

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

[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>



## 自動重播

<details><summary>展開 第一層</summary>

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


[目錄](https://github.com/0pin0/PlayPianoDIY/wiki/%E5%BD%88%E5%A5%8FDIY_%E7%9B%AE%E9%8C%84%E9%A0%81#%E7%9B%AE%E9%8C%84) <BR>
<BR><BR><BR><BR></details>



<BR><BR>
***
[首頁](https://github.com/0pin0/HomeProj/wiki)
[返回](https://github.com/0pin0/PlayPianoDIY/wiki)

## END
