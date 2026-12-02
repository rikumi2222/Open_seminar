# 岡ゼミ オープンゼミ

ボタンを押すと、Google Colab でノートブックが開きます（Googleアカウントが必要です）。

| | ノートブック | 開く |
|---|---|---|
| ① | **Titanic**（前半の解説で使います） | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rikumi2222/Open_seminar/blob/main/titanic/titanic_tutorial.ipynb) |
| ② | **Spaceship Titanic 演習**（後半で使います） | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rikumi2222/Open_seminar/blob/main/spaceship-titanic/spaceship_titanic.ipynb) |
| ③ | **Spaceship Titanic 解説版**（演習の解答例） | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rikumi2222/Open_seminar/blob/main/spaceship-titanic/spaceship_titanic_answer.ipynb) |

> ※ ③は、**演習が終わってから**開いてください。

> ⚠️ ノートブックを開いたら、最初に **「ファイル → ドライブにコピーを保存」** をしてください。
> そのまま編集すると、タブを閉じたときに書いた内容が消えてしまいます。

---

## フォルダ構成

```
Open_seminar/
├── titanic/
│   ├── titanic_tutorial.ipynb          # ① 解説用ノートブック
│   ├── train.csv                       # 学習データ（891行・Survivedあり）
│   └── test.csv                        # 予測用データ（418行）
├── spaceship-titanic/
│   ├── spaceship_titanic.ipynb         # ② 演習用ノートブック（穴埋め形式）
│   ├── spaceship_titanic_answer.ipynb  # ③ 解説版（解答例）
│   ├── train.csv                       # 学習データ（8,693行・Transportedあり）
│   ├── test.csv                        # 予測用データ（4,277行）
│   └── sample_submission.csv
└── README.md
```

## データの出典

- [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)（Kaggle）
- [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic)（Kaggle）
