# omniact_grounding_filtered（OmniACT grounding）

Hugging Face 資料集 [InfiX-ai/omniact_grounding_filtered](https://huggingface.co/datasets/InfiX-ai/omniact_grounding_filtered) 的完整複本。整份 2.45 GB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 在螢幕截圖上點出指定元件 |
| 訓練步驟 | 圖文 RL |
| 規模 | 3,807 題 |
| 用到的訓練框架 | verl-recipe 的 InfiGUI-G1 |
| 授權 | MIT |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `omniact_grounding_filtered/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[InfiX-ai/omniact_grounding_filtered](https://huggingface.co/datasets/InfiX-ai/omniact_grounding_filtered)，revision `15231aa1fccdb6b38a74acd3e5355f8ffc258877`，2026-12-18 下載，收錄 3 個檔案、2,447,268,437 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`omniact_grounding_filtered/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 2,124 | omniact_grounding_filtered |
| `omniact_filtered_train.parquet` | 2,186,478,419 | omniact_grounding_filtered |
| `omniact_filtered_val.parquet` | 260,787,894 | omniact_grounding_filtered |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後合併分割檔：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/omniact_grounding_filtered.git
cd omniact_grounding_filtered
for p in $(find omniact_grounding_filtered -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `omniact_grounding_filtered/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./omniact_grounding_filtered")` 讀，或直接讀裡面的檔案。
