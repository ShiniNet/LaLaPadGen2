<img width="1280" height="352" alt="LalapadGen2_Logo_header1" src="https://github.com/user-attachments/assets/c0736d43-b615-40a7-9b13-bc01ab3b183a" />
<img width="1280" height="932" alt="ProductImages_Github" src="https://github.com/user-attachments/assets/03032c68-08d1-45aa-835f-7e23d26831ce" />

<BR/>  
  
LaLapad gen2 は、
独自設計のダブルトラックパッドを搭載した
ワイヤレス分割キーボードです。

※画像は開発中の物であり、製品版とはわずかに外観が異なる可能性があります。

## 特徴

- 左右に高機能トラックパッドを搭載
- マルチフィンガージェスチャー対応
- 左右に5Wayスイッチ搭載
- テンティングスタンド標準搭載

## キーボード仕様

- 42キー（40%）ロープロファイル
- カラムスタッガード配列
- 19mmキーピッチ
- US配列（デフォルトキーマップ）
- ZMKファームウェア
- 有線 / BLE 対応
- 最大1000mAhバッテリー搭載可能
- 約W150 × D104 × H25 mm
- 約250g（片側）

## その他の機能

- トラックパッドのボタン出力をZMKキーマップで一元管理
- ビルド不要のカーソル/スクロール感度調整（電源を切っても設定が保持されます）
- 慣性カーソル / 慣性スクロール対応
- 視認性の高いLEDインディケーター
- 強力な背面マグネット
- 簡易ガスケットマウント構造

## キットの詳細

- [頒布ページ](https://shininet.booth.pm/items/8039543)
- [ビルドガイド](https://github.com/ShiniNet/LaLaPadGen2/blob/main/guide/BuildGuide.md)
- [ファームウェア](https://github.com/ShiniNet/zmk-config-LalaPadGen2)
- 3Dモデルデータ
  - [ケース本体](https://makerworld.com/ja/models/2441156-lalapad-gen2-keyboard-case#profileId-2678828)
  - [キーキャップ1.5U](https://makerworld.com/ja/models/2807826-choc-v2-lak-like-low-profile-keycaps-1-5u-1u#profileId-3124726)
- [部品表（BOM）](./guide/BomList.md)
- [転売品やサポートに関するガイドライン](https://github.com/ShiniNet/LalaPad/blob/main/doc/ResaleGuideline.md)

## [キーボードの使い方・カスタマイズ](https://github.com/ShiniNet/LaLaPadGen2/blob/main/guide/HowtoUse.md)

## よくある質問
### Q: トラックパッドでどんなことができますか？
- カーソル移動、左右中クリック、ドラッグ、縦横スクロール、ピンチ操作、3本指スワイプによる進む/戻る/仮想デスクトップ切替などができます。ジェスチャの割り当てや感度も ZMK 側で調整できます。

### Q: 左手（右手）デバイスとして片方だけ使用できますか？
- はい。セントラル（親機）側は単独で PC へ接続して使用できます。[リリースページ](https://github.com/ShiniNet/zmk-config-LalaPadGen2/releases/)では標準の **右手親機（デフォルト）** に加え **左手親機（オプション）** の ZIP も個別に配布しているため、左手単体で使いたい場合は左手親機バージョンの ZIP をダウンロードして書き込んでご利用ください。
- なお、ペリフェラル（子機）側を接続しないまま片側運用を続けると子機探索によって通信性能やバッテリー持ちに影響するため、完全な片手専用デバイスとして常時運用したい場合はファームウェア設定でペリフェラル側を無効化することをおすすめします。

### Q: バッテリーの持ちはどれくらいですか？
- 1000mahバッテリー搭載で、セントラル側が毎日デスクワークに使用して1ヶ月以上のバッテリー持ちを確認しています。周辺側はこれの更に数倍持つと思われます。

### Q: どんなOSに対応していますか？
- ZMKファームウェアが対応している各OS（Windows,Linux,Android,macOS,iOS）のキーコードが利用可能です。詳しくはZMKキーコードリスト

### Q: 組立中に基盤or部品を破損してしまいました。基板または部品だけの再購入は可能ですか？
- 可能です。ショップオーナーにご相談ください。部品代の他に配送料がかかること、国内在庫の無い部品は、配送料が高額になってしまう（50$～）可能性があることを予めご了承ください。
- 電子部品など一般流通のあるものは[部品表（BOM）](./guide/BomList.md)より型番や参考購入先の確認ができます。

### Q: 3Dモデルデータを使って印刷したケースを販売しても良いですか？
- 公開しているケースデータはCC-BYライセンスですので、商用利用が可能です。詳細については3Dモデルデータ配布元の表記を参照してください。

## トラブルシューティング
- **接続・入力・トラックパッド・Web UI に関するトラブル**: [キーボードの使い方：困ったときは](./guide/HowtoUse.md#困ったときはトラブルシューティング)
- **組立・はんだ付け・ファームウェア書き込みに関するトラブル**: [ビルドガイド：組立のトラブルシューティング](./guide/BuildGuide.md#組立のトラブルシューティング)

## 注意事項・免責
- 本キーボード自作キットは個人が趣味で開発した作品を頒布しているものであり、またユーザー自身がバッテリー等部品の選定や組み立てを行うという性質上、完成品に対して一般的な製品のような品質や安全性は保障されておらず、十分なサポートや保障を得られない可能性がある事をよく理解し、自己責任でご利用ください。
- 詳しくは頒布ページの表記を確認してください。
<br/><br/>

## CREDITS

### INSPIRATION  
This keyboard layout is inspired by the **Corne** series, known for its split ergonomic design.  
The idea of placing a pointing device under the thumbs comes from the **Keyball** series.  
I also took cues from fully-featured ZMK keyboards like the **Totem** and **roBa** in terms of structure and configuration.

### FIRMWARE  
Huge thanks to the people behind the ZMK project:  
- [Pete Johanson](https://github.com/petejohanson)  
- [Cem Aksoylar](https://github.com/caksoylar)  
- And all the [ZMK Contributors](https://github.com/zmkfirmware/zmk/graphs/contributors)
