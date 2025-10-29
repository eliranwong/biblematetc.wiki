# 第一步 - 申請 Google Gemini API Keys（免費）

1. 開啟網站 https://aistudio.google.com ，然後選擇 `Get Started` ，並使用你個人的 Google Account 登入<img width="1281" height="461" alt="Image" src="https://github.com/user-attachments/assets/e9a54d02-c245-4331-9de2-0764e94bc561" />

2.  於左邊目錄選擇 `Get API Key`，然後在右上角選擇 `Create API Key`

<img width="1617" height="1056" alt="Image" src="https://github.com/user-attachments/assets/63d5f1ab-9ba1-4eee-a213-af58ccf73541" />

3. 先選擇 `Create Project`，例如輸入：BibleMate

<img width="512" height="329" alt="Image" src="https://github.com/user-attachments/assets/97d677d5-22c5-42b2-b9e7-f7106efcb09c" />

4. 輸入 API 名稱方便日後識別，例如輸入：BibleMate

<img width="511" height="283" alt="Image" src="https://github.com/user-attachments/assets/9ceb7476-c56c-4459-90bd-69c4b168fceb" />

5. 複製 Copy 新建立的 API Key，並按你個人方式儲存好，不要與其他人分享這個 API Key。

<img width="1043" height="263" alt="Image" src="https://github.com/user-attachments/assets/6373d1ce-f4f6-4529-899a-3d535a513f4a" />

備註：

* 可以不用理會 Billing，因為 Google 提供免費 Free Tier 使用。
* Free Tier 多用時會有 rate limit 限制，建議如果一家幾口一起使用，多用幾個不同成員的 Google Accounts 分別申請多幾個 API Keys。

# 第二步 - 安裝 python 

1. 開啓 [https://python.org](https://python.org) ，選擇 `Downloads` -> `macOS`，切勿直接下載 3.14 版本，BibleMate AI 目前只支援 python versions 3.9-3.12
<img width="1503" height="660" alt="Image" src="https://github.com/user-attachments/assets/81f0eb85-20ea-4480-8ff5-17c0d4dac0e6" />

2. 選擇 Download [macOS 64-bit universal2 installer](https://www.python.org/ftp/python/3.12.10/python-3.12.10-macos11.pkg)

<img width="987" height="865" alt="Image" src="https://github.com/user-attachments/assets/b3c7bcbb-da7e-4590-8d74-cce13a269605" />

3. 下載後，在你個人電腦的 Downloads 文件夾裏找出新下載檔案，然後雙擊開啓，按指示安裝

<img width="732" height="556" alt="Image" src="https://github.com/user-attachments/assets/7bed2aea-a381-4fa3-b7b9-c1582b88e3e3" />

# 第三步 - 安裝 BibleMate AI 中文版

1. 開啟 `Terminal` app （`Applications` -> `Utilities` -> `Terminal`）

<img width="1032" height="576" alt="Image" src="https://github.com/user-attachments/assets/126afe61-758e-404d-9e9f-8dccd6e9936d" />

2. 開啟後，複製 Copy 下面七行指令，在 Terminal app 貼上 Paste，按 `Enter` 鍵執行

```
cd
python3 -m venv biblematetc
source biblematetc/bin/activate
pip install --upgrade pip "biblematetc[genai]"
echo "alias bmtc='$HOME/biblematetc/bin/bmtc'" >> .zprofile
echo "alias biblemate tc='$HOME/biblematetc/bin/biblematetc'" >> .zprofile
bmtc
```

3. 當 BibleMate AI 第一次打開時，因為 AI 供應端還沒有設定所以還不能運作，先輸入 `Yes` 進行設定

<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/d921ba4c-dcd7-46b1-a000-4d01f21e3886" />

4. 允許 Terminal app 連接網絡

<img width="372" height="360" alt="Image" src="https://github.com/user-attachments/assets/667f10d0-075c-478b-a2f5-717b7decd936" />

5. 若在第 5 行，找出 `DEFAULT_AI_BACKEND` 那行，然後如下圖輸入 `DEFAULT_AI_BACKEND=googleai`

<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/27eaaaa4-d31e-4fc6-ad28-9fafb141bf68" />

6. 若在第 99 行，找出 `GOOGKEAI_API_KEY` 那行，然後如下圖輸入 `GOOGKEAI_API_KEY=xxxxxxxxxxxxxxxxx`, 你需要把 `xxxxxxxxxxxxxxxxx` 取代為你在第一步申請的 Gemini API Key 。如果你有數個 API Keys，就如下圖用 `,` 隔開，例如 `xxxxxxxxxxxxxxxxx,xxxxxxxxxxxxxxxxx,xxxxxxxxxxxxxxxxx`

<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/8293a429-69bb-4fd3-aa72-e8da44ab11b5" />

7. 按 `File` -> `Save` 儲存設定

<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/6f82cc28-140e-4ca1-9d05-130f99e48015" />


<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/e8ac4e3c-fbe8-4500-8356-123034040c85" />

## 備註

* Terminal app，預設是白底黑字，預設的字體也很小。個人建議改用黑底白字，和增加字體大小。可以在 Terminal app 的 Settings 更改。