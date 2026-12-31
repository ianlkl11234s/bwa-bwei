# bwa-bwei｜擲筊神諭

**向 Claude 提問，用臺灣廟裡擲筊的方式得到回答。**

skill 是一組寫好的指示，Claude Code 需要時才載入。裝了這個之後，Claude 會以神明的口吻回答：擲出一筊、說出神明的心聲，再給一句建議。bwa-bwei 是閩南語「擲筊」的羅馬拼音。

[English](README.md) · **繁體中文** · [使用範例](docs/USAGE.md) · [回報問題](https://github.com/ianlkl11234s/bwa-bwei/issues)

## 三種筊

| 筊相 | 意思 |
|---|---|
| 聖筊 | 可以 |
| 笑筊 | 問題不清楚，或你心裡早有答案 |
| 陰筊 | 不可以 |

## 兩個版本

| Skill | 內容 |
|---|---|
| `擲筊` | 14 位神明依職掌分工，例如媽祖管出門、文昌帝君管考試。大事可以請眾神開會。 |
| `擲筊-通用` | 一位不具名的神明，有 5 種口吻可以切換：老派神秘（預設）、禪師、廟公伯伯、文青溫柔、中性莊嚴。 |

## 安裝

```bash
git clone https://github.com/ianlkl11234s/bwa-bwei.git
cd bwa-bwei
./scripts/install.sh
```

這個腳本把兩個 skill 複製到 `~/.claude/skills/`。只想裝一個的話：

```bash
mkdir -p ~/.claude/skills
cp -r skills/擲筊 ~/.claude/skills/          # 眾神版
cp -r skills/擲筊-通用 ~/.claude/skills/     # 通用版
```

接著在 Claude Code 裡說「擲筊」或「問神明」。眾神版可以指定神明，例如「我想問媽祖」。想結束就說「退駕」。

## 使用前請先知道

- **這是趣味作品。** 回答不是任何神明的指示。筊相也不是隨機擲出的，是 Claude 依它對問題的判斷選的。
- **不能代替醫療、法律或理財建議。** skill 要求 Claude 在這類問題上提醒你找專業人員。
- **安全守則：** 出現自傷訊息時，skill 要求停止擲筊並提供求助專線；想傷害他人的問題一律拒答。

如果你需要幫助：衛福部安心專線 1925（24 小時免費）、張老師 1980、生命線 1995。

## 授權

這個 repo 還沒有授權條款。你可以閱讀程式碼；想再利用，請先[開 issue 詢問](https://github.com/ianlkl11234s/bwa-bwei/issues)。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
