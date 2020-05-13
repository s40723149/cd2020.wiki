Welcome to the cd2020 wiki!

解救 cmsimde 空目錄的問題:

1. git clone https://github.com/s40723149/cd2020.git
2. 進入 cd2020 目錄查看, 少兩個目錄內容, cmsimde 中的資料, 以及 .git 中沒有 modules 目錄
3. 從 https://github.com/mdecourse/cmsimde.git 取得 cmsimde 該有的內容, 但是必須從正確的 cmsimde 中取得 .git 檔案換掉 .git 目錄.
4. 從其他同學正常的 cd2020 倉儲中的 .git 目錄中取得 modules 目錄, 放入前述 cd2020/.git 目錄中
5. git add commit push, 就可以讓倉儲與網頁恢復正常運作.
