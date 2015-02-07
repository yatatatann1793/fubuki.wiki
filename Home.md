User(ユーザテーブル)
id		
name		ユーザ名		String
point		所持ポイント	integer
email		メールアドレス	String
password	パスワード	String

Parking	駐車場テーブル		
id			
address	住所		String	
name	駐車場名称	String	
photo	写真		String	バイナリデータで保存
user_id	所持ユーザ名	integer	
memo	備考		String	注釈など

Reservation	予約テーブル		
id
user_id		ユーザID		integer	
parking_id	パーキングID	integer	
start_at	予約開始時間	datetime	
end_at		予約終了時間	datetime	
status		状態		integer		1：希望（承認待ち）　2：可　３：不可

AllowTime	貸出可能時間テーブル（1パーキングにつき最多7レコード）
id		
parking_id	パーキングID	integer
weekday		曜日
start_time	開始時間	
end_time	終了時間	

DenyDate	貸出不可日テーブル	
id		
parking_id	パーキングID	integer
date		貸出不可日	
		


