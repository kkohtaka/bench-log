# モータのデューティ比と回転数

## 目的

エンコーダ付きの DC モータを PWM で回し、デューティ比を変えたときのホイールの回転数 (RPM) を測って、表とグラフにします。
あわせて、モータが回り始めるデューティ比と、回している間の電池の電圧を測り、回転数がデューティ比に比例するかを確認します。

## 配線

主な部品は次のとおりです。

- マイコン: ESPr Developer S3 Type-C (USB で Mac から給電)
- モータドライバ: TB6612 (秋月電子 AE-TB6612-BO)。A 側だけを使用
- モータ: Pololu Romi のモータ 1 個とホイール。エンコーダ基板付きで、ホイール 1 回転が 1440 カウント (A 相・B 相の両エッジ)
- 電池: 単 3 NiMH 6 本の直列 (測定前の電圧は 8.08V)

TB6612 はブレッドボードの溝をまたいで挿し、ピン 1〜9 を 1d〜9d、ピン 10〜18 を 1h〜9h に置いています。
「レール」は a の側の電源レールです。

### 電源とモータ

| TB6612 のピン | つなぎ先 | 挿す穴 |
|---|---|---|
| 1 (VM) | + のレール (電池の +) | 1a |
| 3 (PG) | − のレール (電池の −) | 3a |
| 10 (V) | ESPr の 3.3V | 1j |
| 11 (G) | ESPr の GND | 2j |
| 15 (A1) | ESPr の GPIO11 | 6j |
| 16 (A2) | ESPr の GPIO12 | 7j |
| 17 (AP) | ESPr の GPIO13 (PWM) | 8j |
| 18 (STBY) | ESPr の GPIO14 | 9j |
| 6 (AO1) | エンコーダ基板の M1 | 6a |
| 7 (AO2) | エンコーダ基板の M2 | 7a |

ESPr の GND は − のレールにもつなぎ、電池の − と共通にしています。

同じ番号でも、溝の左 (a〜e) と右 (f〜j) は別の列です。
番号 1 は左が VM (電池の +)、右が V (3.3V) なので、取り違えると 3.3V 側に電池の電圧がかかります。

### エンコーダ

| エンコーダ基板のピン | つなぎ先 |
|---|---|
| VCC | ESPr の VOUT (5V) |
| GND | − のレール |
| A | ESPr の GPIO17。10kΩ で 3.3V にプルアップ |
| B | ESPr の GPIO18。10kΩ で 3.3V にプルアップ |

エンコーダの電源は 5V ですが、A・B は ESPr の GPIO に入るため、プルアップ先は 3.3V にしています。

電池をつなぐ前の配線は次の写真のとおりです。

![電池をつなぐ前の配線](./wiring.webp)

### 通電の前の確認

電池と USB を外した状態で、テスターの導通モードで次の組を確かめました。

| 組 | 期待 | 結果 |
|---|---|---|
| + のレール – − のレール | 鳴らない | 期待どおり |
| TB6612 の V – VM | 鳴らない | 期待どおり |
| TB6612 の V – G | 鳴らない | 期待どおり |
| TB6612 の VM – G | 鳴らない | 期待どおり |
| TB6612 の V – ESPr の 3.3V | 鳴る | 期待どおり |
| エンコーダの VCC – 3.3V | 鳴らない | 期待どおり |
| エンコーダの VCC – + のレール | 鳴らない | 期待どおり |
| エンコーダの A – B | 鳴らない | 期待どおり |

電源は ESPr の USB、電池の −、電池の + の順につなぎ、外すときは逆の順にします。

## コード

シリアルモニタから `analogWrite` に渡す値 (value、0〜191) を送ると、デューティ比が value ÷ 255 に変わります。
回転方向は正転に固定し、上限は 191 (75%) です。範囲外の値は無視します。

エンコーダの A 相・B 相の変化は割り込みで数え、約 1 秒ごとにカウントの差から RPM を計算して表示します。

- RPM = 1 秒のカウントの差 ÷ 1440 × 60

```cpp
const int PIN_GPIO17 = 17;
const int PIN_GPIO18 = 18;

const int PIN_STANDBY = 14;
const int PIN_AIN1 = 11;
const int PIN_AIN2 = 12;
const int PIN_APWM = 13;

volatile int count = 0;

IRAM_ATTR void onChange(void) {
    auto currentA = digitalRead(PIN_GPIO17);
    auto currentB = digitalRead(PIN_GPIO18);

    static int prevA = LOW;
    static int prevB = LOW;

    if (currentA != prevA) {
        prevA = currentA;

        if (currentA == HIGH) {
            if (currentB == LOW) {
                count++;
            } else {
                count--;
            }
        } else {
            if (currentB == HIGH) {
                count++;
            } else {
                count--;
            }
        }
    }
    if (currentB != prevB) {
        prevB = currentB;

        if (currentB == HIGH) {
            if (currentA == HIGH) {
                count++;
            } else {
                count--;
            }
        } else {
            if (currentA == LOW) {
                count++;
            } else {
                count--;
            }
        }
    }
}

void setup(void) {
    Serial.begin(115200);
    attachInterrupt(PIN_GPIO17, onChange, CHANGE);
    attachInterrupt(PIN_GPIO18, onChange, CHANGE);

    pinMode(PIN_STANDBY, OUTPUT);
    pinMode(PIN_AIN1, OUTPUT);
    pinMode(PIN_AIN2, OUTPUT);
    pinMode(PIN_APWM, OUTPUT);

    digitalWrite(PIN_STANDBY, HIGH);
    digitalWrite(PIN_AIN1, HIGH);
    digitalWrite(PIN_AIN2, LOW);
    analogWrite(PIN_APWM, 0);
}

void measureRPM(void) {
    static unsigned long lastTime = 0;
    static int lastCount = 0;

    unsigned long currentTime = millis();
    if (currentTime - lastTime >= 1000) {
        int deltaCount = count - lastCount;
        float rpm = (deltaCount / 1440.0) * 60.0; // 1440 counts per wheel revolution
        Serial.print("RPM: ");
        Serial.print(rpm);
        Serial.print(" (count delta: ");
        Serial.print(deltaCount);
        Serial.println(")");

        lastCount = count;
        lastTime = currentTime;
    }
}

void updateDutyCycle(void) {
    auto input = Serial.readStringUntil('\n');
    if (input.length() == 0) {
        return;
    }
    auto value = atoi(input.c_str());
    if (value < 0 || value > 191) {
        return; // Invalid input
    }
    Serial.print("value=");
    Serial.print(value);
    Serial.print(" duty=");
    Serial.print(100 * value / 255);
    Serial.println("%");
    analogWrite(PIN_APWM, value);
}

void loop(void) {
    measureRPM();
    updateDutyCycle();
}

```

RPM の計算は、間隔をちょうど 1 秒とみなしています。
value を送った直後の行は、`Serial.readStringUntil()` の待ち時間で間隔が 1 秒からずれるうえ、回転数も変わっている途中なので、測定値には使っていません。

## 実測

ホイールを浮かせた無負荷の状態で、正転だけを測りました。

### 回り始めるデューティ比

止まった状態から value を 5 ずつ上げると、3 回とも 15 で回り始めました。
その後の測定では、停止から 14 を送っても回り始めたので、回った最小の値である value = 14 (5%) を回り始める値としました。

### 6 点の測定

RPM は回転が落ち着いてからの値、電池の電圧は回している間にレールの + と − の間で測った値です。

| 点 | value | デューティ比 | 1 秒のカウントの差 | RPM | 電池の電圧 |
|---|---:|---:|---:|---:|---:|
| 1 | 14 | 5% | 240 | 10.0 | 8.05V |
| 2 | 49 | 19% | 1173 | 48.88 | 7.97V |
| 3 | 85 | 33% | 2000 | 83.33 | 7.87V |
| 4 | 120 | 47% | 3110 | 129.6 | 7.79V |
| 5 | 156 | 61% | 3999 | 166.6 | 7.74V |
| 6 | 191 | 75% | 4950 | 206.3 | 7.77V |

点 6 はほかの点より落ち着かず、終わりの 7 行で 204.7〜206.8 RPM の幅がありました。表の値は最後の 3 行の平均です。

![デューティ比と回転数のグラフ](./rpm-graph.png)

## 考察

### 回転数はデューティ比に比例するか

点 2 と点 4 を比べると、デューティ比は 47 / 19 ≒ 2.47 倍ですが、RPM は 129.6 / 48.88 ≒ 2.65 倍で、比例していません。

一方、回り始めた点 1 からの差で比べると、デューティ比は (47 - 5) / (19 - 5) = 3 倍、RPM は (129.6 - 10.0) / (48.88 - 10.0) ≒ 3.08 倍で、近い値になります。
モータは回り始めるデューティ比に達するまで回らないため、回転数は 0% からではなく、回り始めの点からの差におおむね比例すると考えられます。

### 電池の電圧の影響

回している間の電池の電圧は、点 1 の 8.05V に対して点 6 では 7.77V で、0.28V 下がりました。
電流が大きくなり、電池の内部抵抗による電圧降下が増えたためと考えられます。

電池の電圧が下がると、同じデューティ比でもモータにかかる平均の電圧が下がるので、RPM は小さくなる方向に働くと考えられます。

## 壊れたこと・詰まったこと

### 電池の短絡と ESPr の故障

この測定の前に、TB6612 に初めて電池をつないだときに起きた失敗です。

- 症状: モータは一度も回りませんでした。その後 ESPr が熱を持ち、USB をつないでも Arduino IDE から見えなくなりました。
- 原因: 電池の + を 1a、− を 2a に挿していました。1a と 2a はどちらも TB6612 の VM (ピン 1・2) の列で、基板の中でつながっているため、電池 (8.28V) が短絡しました。− は溝の反対側の、G (ピン 11) の列に挿すはずでした。
- 確かめ方: 配線をすべて外して抵抗を測ると、TB6612 の VM の 2 本の間は 0.8Ω でした。ESPr の 3.3V と GND の間も 0.8Ω で、ESPr が壊れたと判断しました。TB6612 の V – VM、V – G、VM – G は 2MΩ 以上で、短絡はありませんでした。
- 分かっていないこと: 短絡した VM の 2 本の間に ESPr は入っておらず、ESPr が壊れた経路は特定できていません。
- 直し方: ESPr を新品に交換しました。TB6612 はその後も正常に動いたので、そのまま使っています。
- 再発防止: 電池の線は TB6612 の近くの穴ではなく電源レールに挿し、レールと VM・PG の間をジャンパ線でつなぐようにしました。電池をつなぐ前に + と − のレールが導通しないことを確かめ、電池の + は最後に挿します。
