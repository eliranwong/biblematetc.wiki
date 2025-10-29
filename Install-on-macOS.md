# 在 macOS 上安裝 MateMate AI 中文版

BibleMate AI 支援 十多個 AI 供應端，如 OpenAI, Google Gemini, xAI, Groq ... 等。這頁介紹其中一個方法，既免費又可以在一般的電腦配備上安裝。

BibleMate AI 支援在 Windows 11, macOS, linux, ChromeOS, Android 上運作，基本的步驟離不開下面三個：

1. 登記 AI 供應雲端服務（如果有好的電腦配備，可以免去這步）
2. 安裝 Python 3.8-3.12（Linux 系統一般都預設安裝了 python，或可免這步）
3. 安裝 BibleMate AI

## 第一步 - 申請 Google Gemini API Keys（免費）

1. 開啟網站 https://aistudio.google.com ，然後選擇 `Get Started` ，並使用你個人的 Google Account 登入<img width="1281" height="461" alt="Image" src="https://github.com/user-attachments/assets/e9a54d02-c245-4331-9de2-0764e94bc561" />

2.  於左邊目錄選擇 `Get API Key`，然後在右上角選擇 `Create API Key`

<img width="1617" height="1056" alt="Image" src="https://github.com/user-attachments/assets/63d5f1ab-9ba1-4eee-a213-af58ccf73541" />

3. 先選擇 `Create Project`，例如輸入：BibleMate

<img width="512" height="329" alt="Image" src="https://github.com/user-attachments/assets/97d677d5-22c5-42b2-b9e7-f7106efcb09c" />

4. 輸入 API 名稱方便日後識別，例如輸入：BibleMate

<img width="511" height="283" alt="Image" src="https://github.com/user-attachments/assets/9ceb7476-c56c-4459-90bd-69c4b168fceb" />

5. 複製 Copy 新建立的 API Key，並按你個人方式儲存好，在第三步有用，在不要與其他人分享這個 API Key。

<img width="1043" height="263" alt="Image" src="https://github.com/user-attachments/assets/6373d1ce-f4f6-4529-899a-3d535a513f4a" />

備註：

* 可以不用理會 Billing，因為 Google 提供免費 Free Tier 使用。
* Free Tier 多用時會有 rate limit 限制，建議如果一家幾口一起使用，多用幾個不同成員的 Google Accounts 分別申請多幾個 API Keys。

## 第二步 - 安裝 python 

1. 開啓 [https://python.org](https://python.org) ，選擇 `Downloads` -> `macOS`，切勿直接下載 3.14 版本，BibleMate AI 目前只支援 python versions 3.9-3.12
<img width="1503" height="660" alt="Image" src="https://github.com/user-attachments/assets/81f0eb85-20ea-4480-8ff5-17c0d4dac0e6" />

2. 選擇 Download [macOS 64-bit universal2 installer](https://www.python.org/ftp/python/3.12.10/python-3.12.10-macos11.pkg) 。你也可以選用其他版本，但需要是在 3.9-3.12 這範圍內。

<img width="987" height="865" alt="Image" src="https://github.com/user-attachments/assets/b3c7bcbb-da7e-4590-8d74-cce13a269605" />

3. 下載後，在你個人電腦的 Downloads 文件夾裏找出新下載檔案，然後雙擊開啓，按指示安裝

<img width="732" height="556" alt="Image" src="https://github.com/user-attachments/assets/7bed2aea-a381-4fa3-b7b9-c1582b88e3e3" />

## 第三步 - 安裝 BibleMate AI 中文版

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

3. 允許 Terminal app 連接網絡

<img width="372" height="360" alt="Image" src="https://github.com/user-attachments/assets/667f10d0-075c-478b-a2f5-717b7decd936" />

4. 輸入在第一步申請的 Google Gemini API Key:

如果不想一個個字打進去，可以把 API Key 先複製 Copy，`然後按 Command+V` 貼上 Paste 這裏：

<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/ee882eae-514f-4406-95cf-a40d1fe632ac" />

<img width="1002" height="697" alt="Image" src="https://github.com/user-attachments/assets/6520bcbf-ee7d-4727-8c1d-2fb36b7e3a69" />

<img width="890" height="124" alt="Image" src="https://github.com/user-attachments/assets/92332717-0011-4504-8bbc-f0b38721e63f" />

## 備註

* Terminal app，預設是白底黑字，預設的字體也很小。個人建議改用黑底白字，和增加字體大小。可以在 Terminal app 的 Settings 更改。