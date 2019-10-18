DWORD GetPrivateProfileInt(<br>
  LPCTSTR lpAppName,        // セクション名<br>
  LPCTSTR lpKeyName,        // キー名<br>
  LPCTSTR lpDefault,        // デフォルトの数値<br>
  LPCTSTR lpFileName        // .ini ファイルの名前<br>
);<br>

戻り値は読み込みが成功した場合指定したキーの値、失敗した場合デフォルトの数値<br>

例<br>
GetPrivateProfileInt(<br>
TEXT("XXX"), <br>
TEXT("XXXXX"),<br>
 0,<br>
 TEXT("../the_destination_of_shadow/XXX.ini"));<br>