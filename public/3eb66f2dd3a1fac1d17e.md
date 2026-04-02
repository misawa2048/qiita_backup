---
title: /> で終わるタグを<...><.../>に変換する
tags:
  - HTML
  - C#
  - 正規表現
  - Unity
  - TextMeshPro
private: false
updated_at: '2022-05-24T02:12:53+09:00'
id: 3eb66f2dd3a1fac1d17e
organization_url_name: null
slide: false
ignorePublish: false
---
```<color=#fff/>```みたいな短縮形のタグを```<color=#fff></color>```のような形に戻したかったのですが、良い方法が見つからなかったので下記のようなプログラムで変換しました。

```
using System.Text.RegularExpressions;

/// <summary>
/// <aaa=bbb/>形式のタグを<aaa=bbb></aaa>に変換
/// </summary>
/// <param name="_msg">タグが含まれる文字列</param>
/// <returns>変換後の文字列</returns>
static string replaceShortTag(string _msg)
{
    string retMsg = _msg;
    var matches = Regex.Matches(_msg, @"<.[^<>]*/>"); // <で始まり/>で終わる
    foreach(var match in matches)
    {
        string matchStr = match.ToString();
        string data = match.ToString().TrimStart('<').TrimEnd('>').TrimEnd('/'); // </>を削除
        string tag = Regex.Replace(data, @"[=| ].*","");
        string longTag = $"<{data}></{tag}>";
        retMsg = retMsg.Replace(matchStr, longTag);
    }
    Debug.Log(_msg + " -> " +retMsg);
    return retMsg;
}
```

```<style=name>太郎</style>こんにちは。<style=flag1/><link=msgptr:0/>```
このようなメッセージが
```<style=name>太郎</style>こんにちは。<style=flag1></style><link=msgptr:0></link>```
こんな形に変換されるようになりました。
**ただし、```<br/>```等、```<br></br>```のように変換されて困るものはあらかじめ除いておく必要があります。**

UnityのTextMeshProは短縮タグを認識してくれなかったのですが、これで正しく認識してくれるようになりました。
