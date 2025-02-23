# talk_face_movie2 とは？

音声ファイル(wav/mp3)と、4種類の顔の画像(png)から、口パク動画(mp4)を生成するWindowsアプリケーションです。

# セットアップ方法

## talk_face_movie2アプリケーションの入手
* こちらのZIPファイルをダウンロードして任意のフォルダに展開してください
    * [talk_face_movie2_0.94.zip](https://github.com/user-attachments/files/18930322/talk_face_movie2_0.94.zip)


## ffmpegのインストール
* mp4のエンコードにffmpegを使用します
* ffmpegをインストールしてください
* こちらのWikiを参照
  * https://github.com/rsna6ce/talk_face_movie2/wiki/howto_setup_ffmpeg_windows11

# 使用方法
* ZIPファイルを展開したフォルダの中の `talk_face_movie2.exe` をダブルクリックして起動してください。プログラムが立ち上がります \
(不明な発行元のメッセージが出る場合があります。詳細情報の文字と実行ボタンを順にクリックします) \
![image](https://github.com/user-attachments/assets/2c8a1566-2052-4dae-83ef-8936b69d4f89)
* 入力ファイル(wav/mp3) 欄の右側`...` ボタンをクリックします \
![image](https://github.com/user-attachments/assets/86fd7ea4-dd77-45f9-8f51-dfa746f98467)
* 入力ファイル(wav/mp3)を選択してください。ダイアログが立ち上がります \
変換したい音声ファイルを選択します。（この例ではtalk_face_movie2付属のサンプルondoku3.mp3を使用します）
![image](https://github.com/user-attachments/assets/5ec892d7-08b8-48bd-85b9-f76bb90e099b)
* 顔画像ファイルが格納されたフォルダを指定します。顔画像フォルダ 欄の右側`...` ボタンをクリックします \
（ZIP展開したフォルダのimageフォルダを使用する場合は省略可。フォルダは`image\`のままでOK）
![image](https://github.com/user-attachments/assets/0da174ee-a2a9-48db-bfd9-640318536adf)
* 顔画像フォルダのface_1.pngを指定してくださいダイアログが開くので、face_1.pngファイルを指定します。 \
（この例ではtalk_face_movie2付属のサンプル画像を使用します） \
![image](https://github.com/user-attachments/assets/8f82bb66-4cbe-4dc0-900d-4d7a80d3af0f)
* ffmpegパスは原則変更する必要がありません。  
（※ffmpegインストール時にシステム環境変数に追加する作業を省略した場合、`...`ボタンを押して、ffmpegを展開したフォルダのbinの中のffmpeg.exeを選択する） \
![image](https://github.com/user-attachments/assets/577ea231-8082-4951-94f9-8ea8ce19f714)
* パラメータ設定は、ちょうどいい値が入っているので、基本的には変更不要です \
![image](https://github.com/user-attachments/assets/83fb78cc-6323-40ff-a1bd-15df3ded35d2)
* 変換開始ボタンを押すと変換が開始されます \
![image](https://github.com/user-attachments/assets/84a670a5-90b2-415f-9fbe-efbd2342f19b)
* 変換完了したら、出力ファイル(mp4)欄のファイルが生成されます \
![image](https://github.com/user-attachments/assets/58704fbd-cda0-48fb-a60c-f08b1c9dc638)
* 出力ファイル(mp4)をダブルクリックして再生テストします \
![image](https://github.com/user-attachments/assets/e3ca38e9-26d3-4a9f-a998-b245199eaff8)



# 顔画像のカスタマイズ方法
顔の画像を変更できます。フォルダに4つのファイル(face_1.png, face_2.png, face_3.png, face_4.png)を格納してください。  \
同じフォルダに4ファイルが格納されていれば、フォルダ名は何でも大丈夫です。 \
顔画像フォルダの`...`ボタンでフォルダを指定します。 \
ファイル形式はpng画像のみ対応しています。4つの画像サイズは同一にしてください。  \
また、**画像の高さと幅は、それぞれ偶数の値**にしてください。

1. `face_1.png` : 普通の顔 \
![image](https://github.com/user-attachments/assets/8c745093-742c-4e5e-88bc-2afac8a4d724)
2. `face_2.png` : 口を小さく開けた顔 \
![image](https://github.com/user-attachments/assets/211236f3-d9d1-49a2-823f-c025625de68d)
3. `face_3.png` : 口を大きく開けた顔 \
![image](https://github.com/user-attachments/assets/bfc4ef26-359a-47b1-8eeb-da459d7ebda1)
4. `face_4.png` : 瞬きしている顔 \
![image](https://github.com/user-attachments/assets/fecc1362-7af5-4209-9105-1960e7c2b3f8)


