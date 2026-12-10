# ESP32 のスライダでサーボを動かす

## 目的

ESPr Developer S3 Type-C を Wi-Fi に接続し、ブラウザのスライダでサーボ SG90 の角度を変えられる Web サーバを `WebServer` ライブラリで実装します。
同じページに分圧回路の中点の電圧を表示し、再読み込みの操作なしで 1 秒ごとに更新します。

また、スライダを速く動かしたときにサーボへ届く指令の数と追従の様子、サーボを動かしている間に分圧の電圧の表示がどれだけ揺れるかを測定値で確認します。

## 配線

新しい部品は使わず、分圧回路とサーボの配線を組み合わせています。

- 分圧回路: ESPr の 3.3V → 8.2kΩ → 中点 → 8.2kΩ → GND。中点を GPIO5 (ADC1) に接続します。
- サーボ SG90:
  - 赤 (電源) → ESPr の VOUT (5V)
  - 茶 (GND) → ブレッドボードの 18b → ESPr の GND (分圧回路と GND を共通にする)
  - 橙 (信号) → ESPr の IO6
- ESPr は USB-C ケーブルで Mac から給電し、Serial もこのケーブルで受け取ります。

サーボの電源を ESPr の 3.3V ピンから取ると、動き始めの大きな電流で 3.3V が落ち込み、ESPr がリセットされるおそれがあります。
そのため、サーボの電源は USB の 5V から取り、信号だけを 3.3V の GPIO から出しています。

分圧の読み取りに ADC1 (GPIO1〜10) を使うのは、ADC2 (GPIO11〜20) が Wi-Fi とハードウェアを共用していて、Wi-Fi と同時に使えないためです。

![配線](./wiring.webp)

## コード

スケッチは 1 本で、次の 3 つのパスを持ちます。

| パス | 役割 |
|---|---|
| `/` | スライダと電圧の表示があるページを返す |
| `/set?angle=N` | サーボを N 度に動かす。0〜180 の範囲外なら 400 を返し、サーボは動かさない |
| `/voltage` | GPIO5 を 10 回読んだ平均の電圧 (mV) をテキストで返す |

ページ側では、スライダの `oninput` で `fetch('/set?angle=' + this.value)` を送り、`setInterval` で 1 秒ごとに `/voltage` を取得して表示を書き換えます。
外部ライブラリ (jQuery など) は使っていません。

```cpp
#include "secrets.h"
#include "WiFi.h"
#include "WebServer.h"
#include "ESP32Servo.h"

const int PIN5 = 5;
const int PIN6 = 6;

WebServer server(80);
Servo sg90;

void handleRoot(void) {
    auto script = "<script>setInterval(function() { fetch('/voltage').then(response => response.text()).then(data => { document.getElementById('voltage').textContent = data; }); }, 1000);</script>";
    auto input = "<input type=\"range\" min=\"0\" max=\"180\" value=\"0\" oninput=\"fetch('/set?angle=' + this.value)\">";
    auto html = "<html><head>" + String(script) + "</head><body><h1>ESP32 Web Server</h1><p>Average voltage: <span id=\"voltage\">-</span> mV</p>" + String(input) + "</body></html>";
    server.send(200, "text/html", html);
}

void handleVoltage(void) {
    int32_t voltage = 0;
    for (int i = 0; i < 10; i++ ) {
        auto v = analogReadMilliVolts(PIN5);
        voltage += v;
    }
    voltage /= 10;
    Serial.print("voltage: ");
    Serial.println(voltage);
    server.send(200, "text/plain", String(voltage));
}

void handleSet(void) {
    if (server.hasArg("angle")) {
        auto angle = server.arg("angle").toInt();
        if (angle < 0 || angle > 180) {
            server.send(400, "text/plain", "Angle must be between 0 and 180");
            Serial.println("Invalid angle: " + String(angle) + ". Must be between 0 and 180.");
            return;
        }
        sg90.write(angle);
        Serial.print("angle: ");
        Serial.println(angle);
        server.send(200, "text/plain", "Angle set to " + String(angle));
    } else {
        server.send(400, "text/plain", "Missing 'angle' parameter");
    }
}

void setup(void) {
    Serial.begin(115200);

    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    while (WiFi.status() != WL_CONNECTED) {
        Serial.print(".");
        delay(500);
    }
    Serial.println(WiFi.localIP());

    server.on("/", handleRoot);
    server.on("/voltage", handleVoltage);
    server.on("/set", handleSet);
    server.begin();

    sg90.attach(PIN6);
}

void loop(void) {
    server.handleClient();
}
```

Wi-Fi の SSID とパスワードは `secrets.h` に分けています。
`secrets.h` はリポジトリに commit せず、次の形で各自用意します。

```cpp
#define WIFI_SSID ""
#define WIFI_PASSWORD ""
```

`server.arg("angle").toInt()` は数値に変換できない文字列に対して 0 を返すため、範囲チェックとは別に、不正な文字列は 0 度の指令として扱われる点に注意します。

## 動作確認

### `curl` で角度を送る

スライダを付ける前に、Mac のターミナルから `curl` で `/set` に角度を送り、Serial の出力とサーボの動きを確かめました。

```sh
curl "http://<ESPr の IP アドレス>/set?angle=90"
```

| 送った値 (`angle=`) | Serial に出た行 |
|---|---|
| 0 | `angle: 0` |
| 90 | `angle: 90` |
| 180 | `angle: 180` |
| 999 (範囲外) | `Invalid angle: 999. Must be between 0 and 180.` |

範囲外の 999 は弾かれ、サーボには渡されませんでした。

### ブラウザのスライダ

Chrome でページを開き、スライダを動かすとサーボの角度が変わることを確認しました。
電圧の表示は、再読み込みの操作なしで 1 秒ごとに更新されました。

![スライダと電圧が表示されたページ](./browser.webp)

スライダを動かしたときのサーボの動きは [slider.mp4](./slider.mp4) にあります。

再読み込みの操作なしで 5 秒間に表示された値は次のとおりです。

| 時刻 (Serial) | 電圧 (mV) |
|---|---:|
| 02:03:47.941 | 1656 |
| 02:03:48.965 | 1649 |
| 02:03:49.988 | 1648 |
| 02:03:51.010 | 1648 |
| 02:03:51.936 | 1649 |

分圧の計算値は 3.3V × 8.2kΩ / (8.2kΩ + 8.2kΩ) = 1650mV で、表示された値はこれに近い値でした。

## 実測と考察

### スライダの速さとサーボの追従

スライダを 0 から 180 まで約 1 秒で動かしたとき、Serial に出た `angle:` の行は 18 行で、サーボは指の動きに追いつきました。

一方、スライダを速く動かすと届いた行は 6 行程度に減り、速く動かし続けるとスライダの動きに対してサーボの動きが遅れる様子が見られました。
スライダの `oninput` はつまみの動きのすべての値で発火するわけではなく、速く動かすほど途中の値が飛ばされて、届く指令の数が減ると考えられます。

### サーボの動作と分圧の電圧の揺れ

| 状態 | 表示された電圧 (mV、5 個) | 幅 (最大 − 最小) |
|---|---|---:|
| サーボを止めている間 | 1645, 1651, 1644, 1650, 1648 | 7mV |
| サーボを動かし続けている間 | 1649, 1670, 1669, 1665, 1733 | 84mV |

サーボを動かしている間の方が、電圧の表示の幅が 12 倍ほど大きくなりました。
サーボは 5V から電源を取っていますが、GND は分圧回路と共通なので、サーボの電流が流れると GND の電位や ESPr の電源が揺れ、ADC の読みに影響していると考えられます。

## 壊れたこと・詰まったこと

### `meta refresh` でスライダが戻る

- 症状: スライダを動かしても、1 秒ごとにつまみが 0 に戻ってしまいました。
- 原因: 電圧を 1 秒ごとに更新するため、最初に `<meta http-equiv="refresh" content="1">` をページに入れていました。ページ全体が 1 秒ごとに再読み込みされ、スライダもその都度 `value="0"` の初期状態に戻っていました。
- 直し方: 電圧だけを返すパス `/voltage` を用意し、ページの JavaScript から `setInterval` で 1 秒ごとに `fetch` して、電圧の表示の部分だけを書き換えるようにしました。これでスライダの状態を保ったまま電圧を更新できました。
