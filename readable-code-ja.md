[English](readable-code) · [한국어](readable-code-ko) · **日本語** · [中文](readable-code-zh) · [Español](readable-code-es)

[ホーム](Home-ja) · [インストール](Installation-ja) · [仕組み](How-it-works-ja)

# readable-code

次に読む人が追えるコードにする。名前は中身を表し、コメントは理由を表す。

## Claude での使い方

何も言わなくてよい。コードを書いたり変更したりするたびに適用される。

## 何をするか

1. 名前は値が何であるかを表す — `n` ではなく `student_name`。
2. コメントは、各行が何をするかではなく、コードがなぜそうなっているかを説明する。
3. 値はコードではなくデータファイルに置く（[no-hardcoding](no-hardcoding-ja) を参照）。

## ファイルとスクリプト

| スクリプト | すること |
| --- | --- |
| `check_code.py <files>` | あいまいな名前、docstring の欠落、コメントのない長い関数を指摘する |

許可される短い名前とあいまいな名前は、`data/` 内のデータファイルにある。

## このスキルを支えるフック

`code-check` は書かれたすべてのコードファイルに対して動く。Python と、`data/languages.json` に載っている言語(JavaScript・TypeScript・Rust・Swift・Go・シェルなど)を読む。git リポジトリのファイルなら、直前のコミットになかった名前だけを指摘する。一行の修正がファイル全体の名前の変更にならないようにするためである。報告するだけで、止めることはない。

## 制限

Python は専用のパーサーで読む。ほかの言語はパターンで読むため、まれに名前を取り違えることがある。`end` でブロックを閉じる言語(Ruby・Lua・Julia・Elixir)は名前だけを見る。

---

[kl-skills](https://github.com/chanikyu/kl-skills/blob/main/README.md) · MIT ライセンス · [Claude Code](https://claude.com/claude-code) 向けに作成
