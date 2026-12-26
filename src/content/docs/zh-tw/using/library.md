---
title: 書庫
description: 書、作者和系列，以及 ABM 怎麼追蹤它們的狀態。
---

**Library** 選單有三個清單：**Books**、**Series** 和 **Authors**。**Add New** 和 **Library Import** 會把東西放進這些清單。**Audible Library** 和 **Conversions** 在它們各自的頁面說明。

## 書

每本書可以是一列概覽、一張海報或一行表格（切換檢視方式的按鈕在工具列上）。每本書都有一個狀態：

- **Wanted**：已監控，還沒有檔案。ABM 會去搜尋它。
- **Downloaded**：檔案在磁碟上。
- **Missing Files**：這本書下載過，但它的檔案已經不在 ABM 預期的地方了。
- **Unmonitored**：ABM 不會去動它。

Books 的篩選器提供 All, Downloaded, Monitored Only, Unmonitored, Missing, Missing Files, Wanted, Upgradable 和 Multiple Files，電腦和手機上都有。**Multiple Files** 會顯示分成多個音訊檔的書。要依其他數量篩選，就在自訂篩選器裡用 **Files**。

打開一本書就能看到它的詳細資料頁：檔案、中繼資料、歷史、ABM 測得的品質，以及 Refresh & Scan 和編輯對話框（見下方）等動作。請看〈[附屬檔案](/zh-tw/using/sidecars/)〉。

詳細頁面也可以單獨寫一個檔案（OPF、NFO 或 metadata.json）、音訊標籤、內嵌封面，或是 **Write All**。在手機上，這些都在 Actions 面板的 **Write to folder and files** 底下。

如果你熟悉 Sonarr：一本書就是一集，一個系列就是把一季和一部劇合在一起，作者則是把兩者分組的一種方式。不同的是，一本書可以屬於好幾個系列，當 ABM 需要選一個時，會用主要系列（集數最小的那個）。

## 系列

**Library > Series** 會列出所有系列，以及已擁有、想要和檔案遺失的數量，可以用 Overview 或 Posters 檢視。系列頁面會顯示整個目錄，包括你沒有的書，可以篩選成 All、In Library 或 Not in Library。**Add Remaining** 或 **Select to Add** 會把缺少的書加進來，狀態是想要；**Refresh Series** 會重新拉取目錄。**Monitor New Books**（All 或 None）決定之後才出的書要不要自動加成想要。請看〈[系列追蹤](/zh-tw/using/series-tracking/)〉。

## 作者

**Library > Authors** 會列出作者，可以用 Overview 或 Posters 檢視。作者頁面會依系列分組顯示他的目錄，每個系列都有已下載數和總數，另外還有他的品質設定檔、類型和評分。**Refresh Catalog** 會重新拉取目錄，**Search Author** 會搜尋這位作者狀態是想要的書。**Monitor New Books** 的用法跟系列一樣，作者一開始是 None。

只要系列或作者在書庫裡還有書，就不能刪除。請先移除那些書。

## 回到清單

從書、系列或作者頁面返回時，**Books**、**Series**、**Authors** 和 **Audible Library** 會回到你離開時的位置，你開啟的那一項也在原來的地方。所有檢視和手機上都一樣。從選單開啟或重新整理的清單會從頂端開始。

在任何檢視中，Ctrl+H 和 Ctrl+E 會跳到 Books 清單的頂端和底端。按 `?` 查看所有鍵盤快速鍵。

## 品質設定檔的繼承

一本書的品質設定檔依序來自：它自己的覆寫設定、它的主要系列、它的主要作者，最後才是預設設定檔。請看〈[設定檔](/zh-tw/settings/profiles/)〉。

## 編輯對話框

書的編輯對話框修改的是 ABM 對它自己的設定，而不是它的中繼資料：

- **Monitored**
- **Quality Profile**（同時編輯好幾本時會顯示 No Change）
- **Path**，用於單本書（有一個重新計算路徑的按鈕）；選取多本時則是 **Root Folder**
- **Tags**
- **Audiobookshelf**：**Write All** 核取方塊會勾選下面所有的方塊，所以儲存一次就會寫入 Audiobookshelf 讀取的所有檔案
- **Write to Directories**：cover.jpg、desc.txt、reader.txt、OPF、NFO 和 metadata.json。OPF 和 NFO 以書的第一個音訊檔命名（例如 `Dune.opf`），沒有音訊時以書名命名
- **Write to Audio Files**：**Write audio tags** 和 **Embed cover art**（把封面寫入音訊檔）

同一個對話框也可以對系列和作者打開，並套用到它們的每一本書。寫入選項會在你儲存時執行。每本書會先寫入資料夾裡的檔案，再寫標籤，最後內嵌封面。書裡沒有內容可寫的檔案（沒有簡介、沒有朗讀者、沒有封面）會被略過，不算錯誤。對一本書或一組書，儲存時你會看到一則警告。對系列或作者，則會默默略過。對系列或作者，任務記錄會列出每次被略過或失敗的檔案寫入。

## 標籤

書、作者和系列都可以加上標籤。標籤會影響索引器、通知、匯入清單和設定檔，也會用來篩選行事曆訂閱。請看〈[標籤](/zh-tw/settings/tags/)〉。

## 選取

選取多列就能一次對好幾個項目動作：監控、搜尋、加標籤、重新命名、刪除。Organize 會先預覽每一次移動和重新命名，請看〈[Book Naming](/zh-tw/settings/media-management/#book-naming)〉。手機上的用法請看〈[在手機上使用](/zh-tw/phone/)〉。Library 的操作會在頁面上以一行顯示結果。刪除書籍作為任務執行，它的結果（包括實際刪除了多少）會記錄在[通知](/zh-tw/system/notifications/)裡。在 Library Import 工作階段中，被拒絕或失敗的資料夾刪除會在頁面上以一行顯示原因，並同時記錄在[通知](/zh-tw/system/notifications/)裡。
