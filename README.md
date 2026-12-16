<p align="center"><img src="logo.png" width="128" alt="Git Me Five"></p>

<h1 align="center">Git Me Five</h1>

<p align="center">簡單好用的 Git 圖形介面：commit graph、分支／stash 管理、逐行解衝突。</p>

<p align="center"><a href="https://github.com/s70487s/git-me-five-releases/releases/latest"><b>⬇ 下載最新版</b></a></p>

---

## 下載

到 **[最新版發佈頁](https://github.com/s70487s/git-me-five-releases/releases/latest)**，在頁面下方的 Assets 選自己的系統：

| 系統 | 下載的檔案 |
|------|-----------|
| macOS（Apple 晶片、Intel 都可以） | `Git.Me.Five-x.y.z-…-universal.dmg` |
| Windows 10／11（64 位元） | `Git.Me.Five-x.y.z-…-win-x64.zip` |

## 安裝

### macOS

1. 打開下載的 `.dmg`，把 **Git Me Five** 拖到「應用程式」。更新時，先結束舊版（⌘Q），跳出詢問時選「取代」。
2. 第一次打開會被系統擋下，因為這個 app 還沒有 Apple 簽章。擇一處理：
   - 在「應用程式」裡對 Git Me Five 按右鍵 →「打開」→ 再按一次「打開」
   - 或到「系統設定 → 隱私權與安全性」，往下找到 Git Me Five，按「仍要打開」
3. 只有第一次需要這樣做，之後直接打開就好。

### Windows

1. 解壓縮下載的 `.zip`，放到固定的位置，例如 `C:\Users\你的名字\Apps\Git Me Five`。
2. 執行資料夾裡的 `Git Me Five.exe`。
3. 如果跳出藍色的 SmartScreen 視窗，按「其他資訊」→「仍要執行」。這個 app 還沒有程式碼簽章，所以會出現這個警告。
4. 更新時，先關掉 Git Me Five，再用新版的資料夾整個取代舊的。

## 需要先裝好

- **Git**：沒裝的話，app 的「檢查連線與金鑰」會告訴你怎麼裝。
- **GitHub CLI（`gh`，選用）**：裝好並 `gh auth login` 之後，才會顯示 PR 徽章、判斷分支是否已透過 PR 合併。沒有也能正常使用。

## 更新

從 0.2.1 開始，有新版時 app 左上角的圖示會變成更新徽章，頁籤列也會出現「新版 x.y.z」，點了就能看更新內容並下載。也可以在左上角的「關於」裡按「檢查更新」。

app 只會通知、不會自動下載或安裝，更新步驟和上面的「安裝」一樣。

0.2.0 以前的版本沒有更新提醒，請手動到發佈頁下載一次。

## 授權

以 [MIT 授權](LICENSE) 釋出。© 2026 HelloJay
