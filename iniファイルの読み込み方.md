DWORD GetPrivateProfileInt(
  LPCTSTR lpAppName,        // セクション名
  LPCTSTR lpKeyName,        // キー名
  LPCTSTR lpDefault,        // デフォルトの数値
  LPCTSTR lpFileName        // .ini ファイルの名前
);

戻り値は読み込みが成功した場合指定したキーの値、失敗した場合デフォルトの数値

例
GetPrivateProfileInt(
TEXT("XXX"), 
TEXT("XXXXX"),
 0,
 TEXT("../the_destination_of_shadow/XXX.ini"));