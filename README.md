# Dwarf Rabbit Character Creator

Unity用のキャラクターメーカーです。顔と体型をスライダーで調整し、髪・髭・眉、肌や瞳の色、そばかす、タトゥーを組み合わせられます。InvectorやUMAランタイムを使わずに、同梱のデモシーンを単独で試せます。

## 機能紹介

- 体型・顔をスライダーで調整し、髪・ひげ・眉を組み合わせられます。
- 「色」タブでは、肌や瞳の色、そばかす、龍・鯉のタトゥーを設定できます。

![キャラメイクの色タブと、背中・腕に入れた鯉のタトゥー](docs/images/character-creator-koi.png)

## 試す

1. GitHubの **Releases** から `DwarfRabbit_CharacterCreator_v0.1.0-preview.13.tgz` をダウンロードします。
2. **Unity 6000.7.0b7 / URP 17.7.0** のプロジェクトを開き、Package Managerの **Install package from tarball…** でそのファイルを指定します。
3. パッケージの **Samples** から **Character Creator Demo** を取り込み、`CharacterCreatorDemo` シーンを開いて **Play** します。Project Settingsの **Active Input Handling** は **Input System Package (New)** または **Both** にします。
4. **体**・**顔**・**色**・**髪・髭**の各タブを試します。龍・鯉のタトゥーとそばかすは **色** にあります。

## 内容と制限

- 髪22、口髭18、あご髭19、眉13。標準スタイルとは別に選べます。
- **この姿を記録** を押すと設定が `MpfbCreatorSession.LastPreset` にJSONで渡ります。ファイルを保存・選択する画面やFBX出力はありません。
- プレビュー版です。別のUnityバージョン、ビルド後の動作、すべての体型・髪型の組み合わせは未検証です。

## ライセンスと出典

同梱する第三者素材にはそれぞれのライセンスが適用されます。詳細はパッケージ内の **Third Party Notices.md** を参照してください。

## ご利用条件

無料でダウンロードし、商用・非商用のゲームに組み込んで利用できます。Dwarf Rabbitの独自コード・独自素材を、素材単体で再配布・販売することはできません。同梱の第三者素材はそれぞれのライセンスに従います。

## 応援する

ダウンロードは無料です。気に入ったら [Buy Me a Coffeeでドワーフラビットを応援する](https://buymeacoffee.com/dwarfrabbit) から任意で応援できます。
