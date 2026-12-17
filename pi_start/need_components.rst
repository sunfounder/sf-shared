.. note::

    こんにちは、SunFounderのRaspberry Pi & Arduino & ESP32愛好家コミュニティへようこそ！Facebook上でRaspberry Pi、Arduino、ESP32についてもっと深く掘り下げ、他の愛好家と交流しましょう。

    **参加する理由は？**

    - **エキスパートサポート**\ ：コミュニティやチームの助けを借りて、販売後の問題や技術的な課題を解決します。
    - **学び＆共有**\ ：ヒントやチュートリアルを交換してスキルを向上させましょう。
    - **独占的なプレビュー**\ ：新製品の発表や先行プレビューに早期アクセスしましょう。
    - **特別割引**\ ：最新製品の独占割引をお楽しみください。
    - **祭りのプロモーションとギフト**\ ：ギフトや祝日のプロモーションに参加しましょう。

    👉 私たちと一緒に探索し、創造する準備はできていますか？[|link_sf_facebook|]をクリックして今すぐ参加しましょう！

他に何が必要ですか？
====================

ロボット開発プラットフォームをセットアップする前に、以下の必須ハードウェアコンポーネントを準備してください。

必須コンポーネント
------------------

* **Raspberry Pi**

  Raspberry Pi は **頭脳** として機能し、すべての計算、センシング、制御タスクを処理します。  
  
  * **対応モデル**\ ：Raspberry Pi 5、Raspberry Pi 4、3、Raspberry Pi Zero 2W  

  .. image:: /_shared/pi_start/img/need_pi.jpg

  
* **電源アダプター**

  使用する Raspberry Pi のモデルに応じて、適切な電源を用意してください。

  .. image:: /_shared/pi_start/img/need_power.png
    :width: 400

  - **Raspberry Pi 5**\ ：5V 5A USB-C（推奨：公式 27W PD 電源アダプター）  
  - **Raspberry Pi 4**\ ：5V 3A USB-C  
  - **Raspberry Pi 3B/3B+**\ ：5V 2.5A Micro-USB  
  - **Raspberry Pi Zero 2W**\ ：5V 2A Micro-USB  

  安定した電源を使用することで、低電圧による問題を防ぎ、安定した動作を確保できます。

* **Micro SD カード**

  Raspberry Pi には内蔵ハードドライブがありません。起動およびすべてのファイル保存は **Micro SD カード** 上で行われます。  
  
  .. image:: /_shared/pi_start/img/need_sd.jpg
    :width: 200

  * 最小容量： **16GB**  
  * 推奨容量：安定性向上のため **32GB**  
  * ブランド：読み書きエラーを避けるため、**SanDisk** や **Samsung** など信頼性の高い製品を使用してください。  
  

オプションコンポーネント
------------------------

必須ではありませんが、以下の周辺機器を用意すると、学習やデバッグ体験が大きく向上します。

* **モニター（HDMI 対応ディスプレイまたは TV）** 

  初心者の方には、HDMI 入力を備えたディスプレイを強くおすすめします。Raspberry Pi OS の設定や、グラフィカルなプログラムの実行が容易になります。  

  .. image:: /_shared/pi_start/img/need_screen.png
    :width: 400

* **HDMI ケーブル（標準 / Mini / Micro）**
 
  Raspberry Pi のモデルによって使用する HDMI コネクタが異なります。お使いの Pi のモデルを確認し、適切なケーブルを準備してください。 
  
  * **Raspberry Pi 4 / 5**\ ：Micro HDMI  
  * **Raspberry Pi 3**\ ：標準 HDMI  
  * **Raspberry Pi Zero 2W**\ ：Mini HDMI  

  .. image:: /_shared/pi_start/img/need_hdmi.png
    :width: 400

* **キーボード & マウス**

  Raspberry Pi OS の初期設定時に非常に役立ちます。後からリモートアクセス（SSH/VNC）に切り替えることもできますが、初心者の方には基本的な USB またはワイヤレスのセットを用意することをおすすめします。  

  .. image:: /_shared/pi_start/img/need_keyboard_mouse.png
    :width: 500
 

**準備のヒント**

* このキットを購入した場合、多くのアクセサリーは同梱されていますが、Raspberry Pi 本体、Micro SD カード、電源アダプターは別途用意する必要があります。  
* どれを購入すればよいか分からない場合、最も安定して汎用性の高い構成は次のとおりです：  
  **Raspberry Pi 4/5（2GB）＋ 公式電源アダプター ＋ 32GB Micro SD カード**  
