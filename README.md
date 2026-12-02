# wanmap-data（BowWowNow 施設データ配信）

BowWowNow（バウワウナウ）は、犬の飼い主同士が集まる場所を地図で探せるiPhoneアプリです。個人開発者 komoni が開発しており、現在はTestFlightの招待制ベータです。

このリポジトリは、その BowWowNow（旧称：WanMap）の施設データ配信リポジトリです。アプリが使う施設データを配信しています。

- アプリ本体：https://github.com/komoni/wanmap
- 公式ページ（LP）：https://komoni.github.io/wanmap/
- 開発者：https://github.com/komoni

## 収録データ

- `facilities.json` … 日本全国のドッグラン・ドッグカフェ等の施設情報（公式サイト・公式SNS等で確認できた公開情報のみ）。収録件数は 798件（2026年12月時点）で、最新の件数は `facilities.json` の `count` が正です。アプリが起動時に新版をチェックし、自動で差し替えます。
- 個人情報は含まれていません。ユーザーがアプリ内で追加・編集した場所の情報も含まれません（端末内にのみ保存されます）。
- データ形式：`{ dataset, version, generatedAt, count, facilities[] }`。施設の追加・修正はこのリポジトリの更新だけで反映でき、アプリの再審査は不要です。

情報の正確性について：営業時間・料金等は変更される場合があります。必ず施設の公式情報をご確認ください。
