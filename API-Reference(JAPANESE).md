# ESP_NowAdhoc ライブラリ API マニュアル

最終更新: 2025-12-19

注意:
- このドキュメントは、リポジトリ説明（グループ設定、役割設定、セキュリティ、ブロードキャストによる自動ピアリング、ハートビートによるピア監視）を基にした API 説明書です。実際の関数名・クラス名・シグネチャはリポジトリ内のヘッダ（.h）やソース（.cpp）を確認して合わせてください。実コードの確認が必要ならリポジトリ内ファイルを読み取って正確な API ドキュメントを生成できます。

このマニュアルは以下を含みます:
- ライブラリ概要
- 必要条件・インストール
- クイックスタート（最短で始める手順）
- API リファレンス（クラス・関数・コールバック）
- 使用例（送受信、ブロードキャスト、自動ピアリング、ハートビート）
- トラブルシューティングと FAQ

---

## 1. ライブラリ概要

ESP_NowAdhoc ライブラリは ESP32 の ESP-NOW を使って簡単にアドホックネットワーク（インフラ不要のメッシュ風ネットワーク）を構築するためのユーティリティです。特徴は次の通りです。

- グループ（ネットワーク）設定: 同じグループ ID を使うデバイス同士で通信
- 役割（role）設定: 例えば「controller」「member」等の役割管理
- セキュリティ設定: 事前共有鍵（PSK）などによりメッセージ保護（利用可能な場合）
- 自動ピアリング: ブロードキャストによる自動検出と接続
- ピア監視: ハートビート送受信でピアの生存監視
- イベントベースの受信コールバック・ピア状態コールバック

---

## 2. 必要条件・インストール

必要環境:
- ESP32 ボード（Arduino-ESP32 コアがインストール済み）
- Arduino IDE または PlatformIO
- このライブラリ（ESP_NowAdhoc）

インストール方法（一般的）:
1. GitHub からクローンする:
   - git clone https://github.com/hinyhiny/ESP_NowAdhoc.git
2. Arduino IDE のライブラリ追加:
   - メニュー -> スケッチ -> ライブラリを管理 -> ZIPからインストール（ZIP を使う場合）
   - 或いはリポジトリを libraries フォルダに配置

PlatformIO:
- lib_deps にローカルパス、または GitHub URL を指定してインストール

---

## 3. クイックスタート

最短で動かすサンプル (概念的なコード、実際の関数名は要確認):

```cpp
#include <Arduino.h>
#include <ESPNowAdhoc.h> // 実際のヘッダ名に合わせて変更

ESPNowAdhoc adhoc;

void onReceive(const uint8_t *mac, const uint8_t *data, size_t len) {
  Serial.printf("Received %u bytes from %02x:%02x:%02x:%02x:%02x:%02x\n",
                (unsigned)len, mac[0],mac[1],mac[2],mac[3],mac[4],mac[5]);
  // データ処理
}

void setup() {
  Serial.begin(115200);
  adhoc.begin();                        // ESP-NOW 初期化
  adhoc.setGroupId("my-group");         // グループを設定
  adhoc.setRole("member");              // 役割を設定
  adhoc.enableAutoPeer(true);           // 自動ピアリングを有効化
  adhoc.onReceive(onReceive);           // 受信コールバック登録
  adhoc.startHeartbeat(5000);           // 5秒周期でハートビート送信
}

void loop() {
  // adhoc.loop() がある場合は呼ぶ
  // adhocが内部で処理しているなら空でも良い
  delay(1000);
}
```

---

## 4. API リファレンス（想定）

以下は一般的な API 提案です。実際の API はソースを確認して合わせてください。

クラス: ESPNowAdhoc

- コンストラクタ / デストラクタ
  - ESPNowAdhoc()
  - ~ESPNowAdhoc()

- 初期化・終了
  - bool begin(uint8_t wifiMode = WIFI_STA)
    - 説明: WiFi モードを設定して ESP-NOW を初期化する。
    - 引数: wifiMode - WiFi モード (例: WIFI_STA, WIFI_AP)
    - 戻り値: 成功なら true
  - void end()
    - 説明: ESP-NOW の終了・リソース解放

- グループ / ネットワーク設定
  - void setGroupId(const char* groupId)
    - 説明: グループ ID を設定。これにより同一グループのみ通信（アプリ側フィルタリング）
  - String getGroupId()

- 役割設定
  - void setRole(const char* roleName)
  - String getRole()

- セキュリティ
  - bool setPresharedKey(const uint8_t *psk, size_t len)
    - 説明: PSK（事前共有鍵）を設定。内部で暗号化に利用する（ライブラリが対応している場合）
    - 戻り値: 設定成功なら true

- ピア管理
  - bool addPeer(const uint8_t mac[6], uint8_t channel = 0)
    - 説明: 指定 MAC をピアとして登録
  - bool removePeer(const uint8_t mac[6])
  - size_t getPeerCount()
  - std::vector<PeerInfo> getPeers()
    - PeerInfo は { uint8_t mac[6]; String role; unsigned long lastSeen; bool connected; }

- 自動ピアリング（ブロードキャスト検出）
  - void enableAutoPeer(bool enable)
  - bool isAutoPeerEnabled()

- 送信
  - bool send(const uint8_t mac[6], const uint8_t *data, size_t len, bool requireAck = true)
    - 説明: 指定ピアにデータを送る（MAC にブロードキャスト用アドレスを指定可能）
    - 戻り値: 送信キュー投入成功
  - bool broadcast(const uint8_t *data, size_t len)
    - 説明: グループ全体へブロードキャスト

- 受信イベント
  - typedef void (*ReceiveCallback)(const uint8_t *mac, const uint8_t *data, size_t len);
  - void onReceive(ReceiveCallback cb)

- ピア状態イベント
  - typedef void (*PeerEventCallback)(const uint8_t *mac, bool joined);
  - void onPeerEvent(PeerEventCallback cb)
    - joined = true -> ピアが参加（検出）した
    - joined = false -> ピアが離脱（タイムアウト）した

- ハートビート
  - void startHeartbeat(unsigned long intervalMs)
    - 説明: 指定間隔でハートビートを送信し、受信タイミングからピアの生存状態を判断
  - void stopHeartbeat()
  - void onHeartbeatReceived(ReceiveCallback cb) または void onPeerHeartbeat(const uint8_t *mac, unsigned long timestamp)

- 設定（オプション）
  - void setChannel(uint8_t channel)
  - uint8_t getChannel()
  - void setRetry(uint8_t retries)
  - void setTimeout(unsigned long ms)
  - void setDebug(bool enabled)

- ユーティリティ
  - String macToString(const uint8_t mac[6])
  - bool parseMac(const String &s, uint8_t mac[6])

戻り値 / エラー処理:
- 多くの関数は bool を返し、成功/失敗を示します。詳細なエラーコードを返す実装も考えられます（enum AdhocError）。

---

## 5. コールバックの署名（例）

受信コールバック:
```cpp
void onReceive(const uint8_t *mac, const uint8_t *data, size_t len);
```

ピアイベント:
```cpp
void onPeerEvent(const uint8_t *mac, bool joined);
// joined == true: ピア参加（join）
// joined == false: ピア離脱（leave / timeout）
```

ハートビート受信:
```cpp
void onHeartbeat(const uint8_t *mac, unsigned long lastSeenTimestamp);
```

---

## 6. 使用例（詳細）

1) ピアを自動検出してテキストメッセージをやり取りする

```cpp
#include <Arduino.h>
#include <ESPNowAdhoc.h>

ESPNowAdhoc adhoc;

void onReceive(const uint8_t *mac, const uint8_t *data, size_t len) {
  String s((const char*)data, len);
  Serial.printf("From %s: %s\n", adhoc.macToString(mac).c_str(), s.c_str());
}

void onPeer(const uint8_t *mac, bool joined) {
  Serial.printf("Peer %s: %s\n", adhoc.macToString(mac).c_str(), joined ? "joined" : "left");
}

void setup() {
  Serial.begin(115200);
  adhoc.begin();
  adhoc.setGroupId("office-lights");
  adhoc.setRole("switch");
  adhoc.onReceive(onReceive);
  adhoc.onPeerEvent(onPeer);
  adhoc.enableAutoPeer(true);
  adhoc.startHeartbeat(3000);
}

void loop() {
  // 2秒ごとにブロードキャストでメッセージ
  static unsigned long last = 0;
  if (millis() - last > 2000) {
    last = millis();
    const char *msg = "ping";
    adhoc.broadcast((const uint8_t*)msg, strlen(msg));
  }
}
```

2) 個別ピアにデータを送る

```cpp
uint8_t peerMac[6] = {0x24,0x6F,0x28,0xAA,0xBB,0xCC};
const uint8_t payload[] = {0x01, 0x02, 0x03};

if (!adhoc.send(peerMac, payload, sizeof(payload))) {
  Serial.println("send failed");
}
```

---

## 7. ハートビートとピアのライフサイクル

- ハートビートを有効にすると、各ノードは定期的にハートビートパケットを送信します。
- ライブラリは受信側で最終受信時刻を記録し、一定期間（例: 3×interval）を超えたピアを「死んだ」として離脱イベントを発生させます。
- ハートビートには簡易のステータス情報（役割、バッテリ、シグナル強度など）を含めることができます（ライブラリの実装次第）。

推奨パラメータ:
- ハートビート間隔: 2〜10 秒（用途に応じて）
- タイムアウト判定: 2〜4 倍の間隔

---

## 8. ブロードキャスト／自動ピアリングの設計注意点

- ESP-NOW ブロードキャストは届く範囲が限られるため、同一チャネルにすること。
- AP（WIFI_AP）モードや STA モードの違いで動作に差が出る場合がある（ESP32 の WiFi スタックの制約）。
- ブロードキャストで大量のデバイスを一斉に検出すると衝突や再送が発生するため、ランダム遅延を挿入する設計が推奨されます。
- セキュリティを有効にする場合は鍵管理に注意。PSK を平文で配布すると逆に危険です（プロビジョニング手順を設けること）。

---

## 9. トラブルシューティング

- 受信が来ない
  - 同じチャネル、同じグループ ID を使っているか確認する。
  - WiFi モードの競合（AP と STA）に注意する。
  - MAC アドレスのバイト順に注意（表示と内部表現）。

- ピアが頻繁に切断される
  - ハートビート間隔を長くするか、タイムアウト設定を緩める。
  - 電波品質（RSSI）や干渉を確認する。

- 暗号化・PSK が効かない
  - 実装が ESP-NOW ネイティブ暗号と互換か確認。暗号化を独自で実装している場合は鍵の共有方法を確認する。

---
