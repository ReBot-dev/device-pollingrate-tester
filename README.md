# device-pollingrate-tester

![test](https://github.com/ReBot-dev/device-pollingrate-tester/actions/workflows/test.yml/badge.svg)

**[日本語](#日本語)** | **[English](#english) (AI)**

---

## 日本語

デバイスがパソコンに報告を送った時刻を標準入力から読み、隣り合う時刻の差(報告の間隔、秒)を1行ずつ標準出力に出すコマンド `dpt` です。
マウスなどのポーリングレート(1秒あたりの報告回数)を調べるのに使えます。

### 対象のデバイス

動かしている間、報告を送り続けるデバイスに使えます。

- 対応: マウス(動かしている間)、ジャイロ付きのゲームパッド、ペンタブレット(ペンを浮かせている間)
- 非対応: 一般的なキーボード(キーを押したとき・離したときにしか報告しないため)

### インストール

```bash
$ git clone https://github.com/ReBot-dev/device-pollingrate-tester.git
$ cd device-pollingrate-tester
```

### 入力と出力

- 入力: 1行に1つ、時刻を秒で書いた数字
- 出力: 隣り合う時刻の差(秒)。N 行入力すると N−1 行出力します

```bash
$ seq 0 0.25 1 | ./dpt
0.25
0.25
0.25
0.25
```

### マウスのポーリングレートを測る

[evtest](https://cgit.freedesktop.org/evtest/) でデバイスの報告を記録し、報告1回ごとに1つ出る `SYN_REPORT` の行から時刻を取り出して `dpt` に渡します。

0. evtest をインストールする

   ```bash
   $ sudo apt install evtest
   ```

1. デバイスの番号を調べる(一覧が出たら Ctrl+C で終了)

   ```bash
   $ sudo evtest
   ```

2. 記録する(`N` は手順1で調べた番号)。マウスを動かし続け、数秒たったら Ctrl+C で止める

   ```bash
   $ sudo evtest /dev/input/eventN > mouse.log
   ```

3. 間隔を出す

   次の例は、最初の4回分の報告から間隔を3つ出したものです(`head -n 4` を外すと、すべての間隔が出ます)。
   手順3と4の出力は、`Topre Corporation REALFORCE_MOUSE`(1000 Hz に設定)を約2秒記録したときのものです。

   ```bash
   $ grep SYN_REPORT mouse.log | head -n 4 | awk '{print $3}' | tr -d , | ./dpt
   0.002994060516357422
   0.000965118408203125
   0.0009329319000244141
   ```

4. ポーリングレートを読む

   間隔をミリ秒に丸めて、同じ値が何回出たかを数えます。一番多い間隔がポーリングの間隔です。

   ```bash
   $ grep SYN_REPORT mouse.log | awk '{print $3}' | tr -d , | ./dpt | awk '{printf "%.0f\n", $1 * 1000}' | sort -n | uniq -c
      2154 1
        22 2
         1 3
   ```

   この例では 1 ミリ秒(0.001 秒)が 2154 回で一番多いので、ポーリングレートは 1 / 0.001 = 1000 Hz です。

注意:

- 記録される時刻にはばらつきがあるため、間隔はちょうど 0.001 秒にはなりません(上の例では、ほとんどが 0.0009〜0.0011 秒)
- 報告が抜けたところは、2倍や3倍の間隔として出ます(上の例の 2 ミリ秒と 3 ミリ秒)
- マウスを止めている間は報告が来ないため、その部分は大きな間隔として出力されます
- 大きな時刻(1970年からの秒数など)を扱うため、出力には 1μ秒より小さい誤差が出ます

### 終了ステータス

| 値 | 意味 |
|---|---|
| 0 | 正常終了(入力が1行だけのときは何も出力せずに終了) |
| 3 | 数字でない行(空行を含む)があった |
| 4 | 入力が空だった |

エラーのメッセージは標準エラー出力に出します。

### 必要なソフトウェア

- Python
  - テスト済みバージョン: 3.10〜3.14

### テスト環境

- Ubuntu 26.04

### ライセンス

- このソフトウェアパッケージは、3条項 BSD ライセンスの下、再頒布および使用が許可されます。
- © 2026 ReBot

---

## English

`dpt` reads the times at which a device sent reports to the computer from standard input, and writes the differences between neighboring times (the report intervals, in seconds) to standard output, one per line.
It can be used to check the polling rate (reports per second) of a mouse or other device.

### Supported devices

It works with devices that keep sending reports while in use.

- Works: mice (while moving), gamepads with a gyro, pen tablets (while the pen is hovering)
- Does not work: typical keyboards (they report only when a key is pressed or released)

### Installation

```bash
$ git clone https://github.com/ReBot-dev/device-pollingrate-tester.git
$ cd device-pollingrate-tester
```

### Input and output

- Input: one time per line, in seconds
- Output: the difference between neighboring times, in seconds. N input lines give N−1 output lines

```bash
$ seq 0 0.25 1 | ./dpt
0.25
0.25
0.25
0.25
```

### Measuring the polling rate of a mouse

Record the device reports with [evtest](https://cgit.freedesktop.org/evtest/), take the time from each `SYN_REPORT` line (one per report), and pass it to `dpt`.

0. Install evtest

   ```bash
   $ sudo apt install evtest
   ```

1. Find the device number (press Ctrl+C after the list is shown)

   ```bash
   $ sudo evtest
   ```

2. Record (`N` is the number from step 1). Keep moving the mouse, and press Ctrl+C after a few seconds

   ```bash
   $ sudo evtest /dev/input/eventN > mouse.log
   ```

3. Get the intervals

   The following example takes the first 4 reports and prints 3 intervals (remove `head -n 4` to print all intervals).
   The output in steps 3 and 4 is from a `Topre Corporation REALFORCE_MOUSE` (set to 1000 Hz), recorded for about 2 seconds.

   ```bash
   $ grep SYN_REPORT mouse.log | head -n 4 | awk '{print $3}' | tr -d , | ./dpt
   0.002994060516357422
   0.000965118408203125
   0.0009329319000244141
   ```

4. Read the polling rate

   Round the intervals to milliseconds and count how many times each value appears. The most frequent interval is the polling interval.

   ```bash
   $ grep SYN_REPORT mouse.log | awk '{print $3}' | tr -d , | ./dpt | awk '{printf "%.0f\n", $1 * 1000}' | sort -n | uniq -c
      2154 1
        22 2
         1 3
   ```

   In this example, 1 ms (0.001 s) appears 2154 times and is the most frequent, so the polling rate is 1 / 0.001 = 1000 Hz.

Notes:

- The recorded times vary slightly, so the intervals are not exactly 0.001 s (in the example above, most are between 0.0009 and 0.0011 s)
- Where a report is missing, the interval is 2 or 3 times as long (the 2 ms and 3 ms rows in the example above)
- No reports arrive while the mouse is not moving, so those parts appear as large intervals
- Because the times are large numbers (such as seconds since 1970), the output has an error smaller than 1 μs

### Exit status

| Value | Meaning |
|---|---|
| 0 | Success (with only one input line, nothing is printed) |
| 3 | A line that is not a number (including an empty line) was found |
| 4 | The input was empty |

Error messages are written to standard error.

### Requirements

- Python
  - Tested versions: 3.10 to 3.14

### Tested on

- Ubuntu 26.04

### License

- This software package is licensed under the BSD 3-Clause License, and redistribution and use are permitted under its terms.
- © 2026 ReBot
