[日本語のテキストはこちらをクリックしてください。](#はじめに)  
&nbsp;

## Introduction

Unfortunately, despite the the Early Access build of the Moogle Chocobo Carnival working almost flawlessly, a bug was discovered recently that caused it to corrupt the game files when disabling the mod.

**The official release of this mod is now available and does not have this bug anymore.**

This page will serve as a guide to fixing the problems that this bug has caused.  
&nbsp;

## How do I check if the bug has affected me?

If you still have the mod enabled, you first need to disable it. Once disabled, you can check one of the files that is known to be deleted. Paste the following URI into the address bar of the Asset Explorer then hit the `Enter` key.
```
data://environment/common/props/co_pr_gscan1/materials/co_pr_gscan1_01_$h.autoext
```

If the bug is affecting you, you will notice a red error bar. If it is not affecting you, the file preview should load as expected.  
&nbsp;

## How do I fix it?

The first thing to try is following the steps below. There is a more detailed version of these steps with pictures [here](https://github.com/Kizari/Flagrum/wiki/Using-the-Mod-Manager#important-preparation) if you need a more in-depth explanation.

1. Disable all your enabled mods
2. Verify your game files via Steam (or you can restore your game files from a backup if you do not use Steam)
3. Reindex your game files in Flagrum's "Settings" tab  

This should resolve the issue in most cases. You can skip to the next section for information on how to verify that the issue is fixed. If the issue is still present for you, unfortunately Steam is failing to correctly restore the corrupted files. If this is the case for you, you will need to follow these steps instead:

1. Disable all your enabled mods
2. Uninstall FFXV via Steam
3. Go into the folder FFXV was installed in and delete any residual files that are still there
4. Install FFXV via Steam
5. Reindex your game files in Flagrum's "Settings" tab

The issue should now be entirely resolved. You can follow the steps in the next section to confirm this.  
&nbsp;

## How do I confirm that the bug has been resolved?

Follow the steps outlined in the [How do I check if the bug has affected me?](#how-do-i-check-if-the-bug-has-affected-me) section again. If the bug is resolved, you will no longer receive the red error bar.  
&nbsp;

## How do I prevent it from happening again?

Delete the Moogle Chocobo Carnival Early Access mod. The official release is now available, so you should download and install that one instead once you have followed the above sections and verified that the bug is gone. The official release does not have this issue, so you will not need to worry about the issue recurring.  
&nbsp;



&nbsp;  

## はじめに

残念ながら、モグチョコのアーリーアクセスビルドはほぼ完璧に動作していたにもかかわらず、最近バグが発見され、MODを無効にする際にゲームファイルを破損してしまうことが判明しました。

**このMODの公式リリースは現在入手可能で、このバグはもうありません**。

本ページは、この不具合による不具合を修正するためのガイドとなるものです。  
&nbsp;

## バグが影響しているかどうかを確認するにはどうしたらいいですか？

MODがまだ有効になっている場合は、まずMODを無効化する必要があります。無効化した後、削除されたことが確認されているファイルの一つを確認することができます。以下のURIをアセットブラウザのアドレスバーに貼り付け、`Enter`キーを押してください。
```
data://environment/common/props/co_pr_gscan1/materials/co_pr_gscan1_01_$h.autoext
```
バグが影響している場合は、赤いエラーバーが表示されます。影響がない場合は、ファイルプレビューは期待通りに読み込まれます。  
&nbsp;

## どうすれば直るのか？

まず、以下の手順で試してみてください。この手順について、より詳しい説明が必要な場合は、写真付きの詳細版[こちら](https://github.com/Kizari/Flagrum/wiki/MOD%E3%83%9E%E3%83%8D%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B#%E9%87%8D%E8%A6%81%E3%81%AA%E6%BA%96%E5%82%99)があります。

1. 有効になっているMODをすべて無効にする
2. Steamでゲームファイルを整合性を検証（Steamを使用しない場合は、バックアップからゲームファイルを復元することも可能です）
3. Flagrumの「設定」タブでゲームファイルのインデックスを再作成する

これでほとんどの場合、問題は解決するはずです。問題が解決されたことを確認する方法については、次のセクションに進むことができます。問題がまだ残っている場合は、残念ながらSteamが破損したファイルを正しく復元できていません。この場合、代わりに以下の手順を実行する必要があります：

1. 有効になっているMODをすべて無効にする
2. Steam経由でFFXVをアンインストールする
3. FFXVがインストールされていたフォルダに入り、残っているファイルを削除する
4. SteamでFFXVをインストールする
5. Flagrumの「設定」タブでゲームファイルのインデックスを再作成する。

これで問題は完全に解決されたはずです。次のセクションの手順で確認できます。   
&nbsp;

## バグが解消されたことを確認するにはどうすればよいですか？

[「バグの影響を受けたかどうかを確認するにはどうすればよいですか」](#バグが影響しているかどうかを確認するにはどうしたらいいですか)に記載されている手順を再度行ってください。バグが解消されていれば、赤いエラーバーは表示されなくなります。   
&nbsp;

## どうすれば再発防止になるのでしょうか？

モグチョコの早期アクセスMODを削除してください。正式リリースが公開されていますので、上記の項目に従ってバグがなくなったことを確認したら、代わりにそちらをダウンロードし、インストールしてください。正式リリースにはこの問題はありませんので、問題が再発する心配はありません。 