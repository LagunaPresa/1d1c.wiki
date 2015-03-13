memo
===

## sbt が起動できなくなった

```
$ sbt
[info] Loading project definition from /Users/LagunaPresa/repo/myproject/project
java.io.FileNotFoundException: /Users/LagunaPresa/repo/myproject/project/target/config-classes/$1cf0c3d7a029f9294f19.cache (No such file or directory)
	at java.io.FileInputStream.open(Native Method)
	at java.io.FileInputStream.<init>(FileInputStream.java:138)
	at sbt.Using$$anonfun$fileInputStream$1.apply(Using.scala:80)
	at sbt.Using$$anonfun$fileInputStream$1.apply(Using.scala:80)
	at sbt.Using$$anon$2.openImpl(Using.scala:72)
	at sbt.OpenFile$class.open(Using.scala:46)
	at sbt.Using$$anon$2.open(Using.scala:70)
...
```

### やったこと
- 何か変な設定をしたかと思い、とりあえず適当なところまで ```git reset``` ```git clean``` してみるも回復せず。
- メッセージ通りに ```/Users/LagunaPresa/repo/myproject/project/target/config-classes/``` を見に行くと確かに ```$1cf0c3d7a029f9294f19.cache``` というファイルはない。 ```$1cf0c3d7a029f9294f19.class``` というのはあった。
- target ディレクトリだし消しても再生するでしょと思って

  ```
  rm -rf /Users/LagunaPresa/repo/myproject/project/target/*
  ```

- sbt 起動するようになった。

### 原因？
- ターミナルから直接 sbt でビルドしてた時に、 IntelliJ も後ろでビルドしてたと思う。普段は気にしてないけどたまに競合するのかな？
