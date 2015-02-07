# Reservation(予約) やること
## モデル
### 定数宣言する 篠原
* weekday
* status

### association 篠原
belongs_to :user, parking

### 予約可能かどうか判定するメソッド作成
* AllowTimeに「予約希望の曜日」と「予約希望の時間」がマッチする AND
* DenyDateに「予約希望の日付」がマッチしない AND
* 「予約希望の時間」に、だれも予約を入れていない駐車場

## コントローラ
### index
予約の一覧
貸す予定（Reservation.parking.user = login_user）
借りる予定（Reservation.user = login_user）

### show
予約の詳細

### new, crate 大谷
予約を入れる

### edit, update
予約を変更する

### destroy
予約を削除する

### 予約の申請があったとき、駐車場の持ち主ユーザに通知する
statusを変更

### 駐車場の持ち主ユーザは、「承認」か「拒否」を選ぶ
承認した場合、statusを承認に変更し、user.pointを変更
拒否した場合、statusを拒否に変更

## ビュー
