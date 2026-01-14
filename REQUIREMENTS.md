# WebRTC SFU 要件定義書

## 1. 概要

### 1.1 プロジェクト目的
Go言語を用いたWebRTC SFU（Selective Forwarding Unit）サーバーの開発

### 1.2 SFUとは
SFUは、各参加者からのメディアストリームを受信し、他の参加者に選択的に転送するサーバー。MCU（Multipoint Control Unit）と異なり、メディアのトランスコードを行わないため、サーバー負荷が低い。

## 2. 機能要件

### 2.1 コア機能

#### 2.1.1 シグナリング
- [ ] WebSocket経由でのシグナリング処理
- [ ] SDP（Session Description Protocol）のオファー/アンサー交換
- [ ] ICE candidate の交換
- [ ] ルーム管理（作成、参加、退出）

#### 2.1.2 メディア処理
- [ ] 映像ストリームの受信・転送（VP8、VP9、H.264対応）
- [ ] 音声ストリームの受信・転送（Opus対応）
- [ ] Simulcast対応（複数品質レイヤーの送信）
- [ ] SVC（Scalable Video Coding）対応

#### 2.1.3 接続管理
- [ ] PeerConnection の確立・維持
- [ ] ICE（STUN/TURN）対応
- [ ] 接続状態の監視とリカバリー
- [ ] Graceful disconnection処理

### 2.2 ルーム機能

#### 2.2.1 ルーム管理
- [ ] ルームの動的作成・削除
- [ ] 参加者の入退室管理
- [ ] ルームごとの最大参加者数制限
- [ ] ルームメタデータの管理

#### 2.2.2 参加者管理
- [ ] 参加者の識別（ユニークID）
- [ ] 参加者のメディア状態管理（ミュート、カメラON/OFF）
- [ ] 参加者リストの配信

### 2.3 品質制御

#### 2.3.1 帯域幅制御
- [ ] REMB（Receiver Estimated Maximum Bitrate）対応
- [ ] Transport-CC（Transport-wide Congestion Control）対応
- [ ] 動的ビットレート調整

#### 2.3.2 品質選択
- [ ] Simulcast レイヤー選択（low/mid/high）
- [ ] 受信者ごとの品質設定
- [ ] ネットワーク状況に応じた自動品質調整

## 3. 非機能要件

### 3.1 パフォーマンス
- 同時接続数: 最低1,000接続/サーバー
- 遅延: メディア転送遅延 50ms以内
- CPU使用率: 1,000接続時に70%以下
- メモリ使用量: 1接続あたり10MB以下

### 3.2 スケーラビリティ
- [ ] 水平スケーリング対応
- [ ] ロードバランサー対応
- [ ] マルチサーバー間のルーム同期（オプション）

### 3.3 可用性
- 稼働率: 99.9%以上
- [ ] ヘルスチェックエンドポイント
- [ ] Graceful shutdown対応
- [ ] 自動再接続機能

### 3.4 セキュリティ
- [ ] TLS/DTLS-SRTP による暗号化
- [ ] 認証トークンによるアクセス制御
- [ ] レート制限
- [ ] DDoS対策

### 3.5 監視・運用
- [ ] Prometheus メトリクス出力
- [ ] 構造化ログ出力（JSON形式）
- [ ] 接続統計情報のAPI提供
- [ ] トレーシング対応（OpenTelemetry）

## 4. 技術要件

### 4.1 使用技術
- **言語**: Go 1.21以上
- **WebRTC**: pion/webrtc v3
- **WebSocket**: gorilla/websocket または nhooyr.io/websocket
- **ログ**: slog（標準ライブラリ）
- **設定管理**: 環境変数 + YAML

### 4.2 アーキテクチャ
```
┌─────────────┐     ┌─────────────────────────────────────┐
│   Client    │────▶│           SFU Server                │
│  (Browser)  │◀────│  ┌─────────┐  ┌─────────────────┐  │
└─────────────┘     │  │Signaling│  │  Media Router   │  │
                    │  │ Server  │  │                 │  │
┌─────────────┐     │  └─────────┘  └─────────────────┘  │
│   Client    │────▶│  ┌─────────┐  ┌─────────────────┐  │
│  (Browser)  │◀────│  │  Room   │  │  PeerConnection │  │
└─────────────┘     │  │ Manager │  │    Manager      │  │
                    │  └─────────┘  └─────────────────┘  │
                    └─────────────────────────────────────┘
```

### 4.3 API設計

#### 4.3.1 WebSocket シグナリング API
```json
// ルーム参加
{ "type": "join", "roomId": "room-123", "peerId": "peer-456" }

// オファー送信
{ "type": "offer", "sdp": "..." }

// アンサー送信
{ "type": "answer", "sdp": "..." }

// ICE candidate
{ "type": "candidate", "candidate": "..." }

// メディア状態変更
{ "type": "mediaState", "audio": true, "video": false }
```

#### 4.3.2 REST API
- `GET /health` - ヘルスチェック
- `GET /metrics` - Prometheusメトリクス
- `GET /api/v1/rooms` - ルーム一覧
- `GET /api/v1/rooms/{id}` - ルーム詳細
- `GET /api/v1/stats` - 統計情報

## 5. 開発要件

### 5.1 コード品質
- [ ] ユニットテストカバレッジ 80%以上
- [ ] 統合テスト
- [ ] golangci-lint によるリント
- [ ] Go標準のコードフォーマット

### 5.2 ドキュメント
- [ ] API仕様書
- [ ] デプロイメントガイド
- [ ] アーキテクチャドキュメント

### 5.3 CI/CD
- [ ] GitHub Actions によるCI
- [ ] Docker イメージビルド
- [ ] 自動テスト実行

## 6. 制約事項

### 6.1 技術的制約
- ブラウザ互換性: Chrome、Firefox、Safari、Edge（最新2バージョン）
- NAT traversal: STUN/TURN サーバーが別途必要

### 6.2 スコープ外
- 録画機能（将来対応検討）
- 画面共有（初期バージョンではスコープ外）
- MCU機能（トランスコード）
- SIP/PSTN連携

## 7. マイルストーン

### Phase 1: 基盤構築
- プロジェクト構成
- シグナリングサーバー実装
- 基本的なPeerConnection確立

### Phase 2: コア機能
- ルーム管理
- メディアストリーム転送
- 複数参加者対応

### Phase 3: 品質・安定性
- Simulcast対応
- 帯域幅制御
- エラーハンドリング強化

### Phase 4: 運用対応
- メトリクス・ログ整備
- ヘルスチェック
- ドキュメント整備
