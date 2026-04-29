# PICO-TNC D+ は以下のコマンドを実装しています。

- 自局設定
  - MYCALL (mycall ja1umw-2)
    - 自局コールサインを設定します。
    - SSIDについては別途記載。
  - MYALIAS (myalias RELAY)
    - 自局で処理する宛先,中継局名の別名。
    - 通常は設定しない。
- ネットワーク設定
  - UNPROTO (unproto js1ycp-14 via ariss-1)
    - 宛先 VIA 経路 の設定。
    - 通常は不特定の相手先として CQ を設定しておく。
    - 詳しくは別途記載。
  - MONitor (mon off|me|we|all)
    - 受信時にホストへ通知するパケットフィルタ
    - OFF 出力なし。
    - ME  MYCALLに該当する宛先のみ受信。
    - WE  MYCALL or UNPROTOに該当する宛先のみ受信。
    - ALL 全て受信。

- 通信運用
  - CONverse (con)
    - チャットモード
    - 入力したテキストをUIフレームに整形して送信します。

- 自動運用
  - BTEXT (btext Bob)-100 chars max
  - BEACON (beacon every n)- n=0 is off and 1<n<60 mins
  - DIGIpeat (digi off|alias|mycall|both; digi on=both)

- GPS / センサー入力設定
  - GPS (gps $GPGGA or gps $GPGLL or gps $GPRMC)

- 電子署名, QSL機能
  - PRIVKEY GEN (privkey gen [m|p|mona1|p2pkh|p2sh|p2wpkh])
  - PRIVKEY SET (privkey set [m|p|mona1|p2pkh|p2sh|p2wpkh|WIF|RAW])
  - PRIVKEY SHOW (privkey show)
  - SIGN MSG (sign msg <text>)
  - SIGN QSL (sign qsl ..., sign recovery {JSON}<sig>)
  - SIGN ADV (sign adv -name ... -bio ...)

- ハードウェア設定
  - TXDELAY (txdelay n|nms|ns, 0..1000ms; unitless n keeps legacy 10ms units)
  - AXDELAY (axdelay n|nms|ns, 0..1000ms; unitless n keeps legacy 10ms units)
  - AXHANG (axhang n|nms|ns, 0..1000ms; unitless n keeps legacy 10ms units)

- その他の設定、診断、システム管理
  - CALIBRATE (Calibrate Mode - Testing Only)
  - TERMTEST (termtest) - Raw terminal byte inspector (Ctrl+C to exit)
  - ECHO (echo on or echo off)
  - PERM (PERM)
  - ABOUT (about) - Version Information
  - SYSTEM (system usb_bootloader) - guarded reboot to USB BOOTSEL mode

## 変更点
