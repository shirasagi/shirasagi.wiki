## Java Script を使用した view のテスト

### 準備

SHIRASAGI では、[Poltergeist](https://github.com/teampoltergeist/poltergeist) を使用しています。
Poltergeist を使用するには [PhantomJS](http://phantomjs.org/) 1.8.1 位上が必要です。
PhantomJS は、Windows / Max / Linux 向けにバイナリがダウンロードできるので、バイナリをダウンロードしインストールします。

CentOS 64bit で `phantomjs` コマンドを `/usr/local/bin/ へインストールする例:

```bash
$ cd /usr/local/src
$ sudo wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2
$ sudo tar jxvf phantomjs-1.9.7-linux-x86_64.tar.bz2
$ cd phantomjs-1.9.7-linux-x86_64
$ cp -p bin/phantomjs /usr/local/bin
```

### Java Script のテスト

`js: true` をつけると、Poltergeist が有効になり、Java Script のテストが出来るようになります。

```ruby
describe "#new", js: true do
  ...
end
```

参考:
* https://github.com/shirasagi/shirasagi/blob/master/spec/features/workflow/routes_spec.rb#L31-59

### Tips

#### スクリーンショット

`page.save_screenshot("filename.png")` でスクリーンショットが取れます。
しかし、Mac でない場合、日本語が正しく表示されないので残念なスクリーンショットが取れます。
そんな残念なスクリーンショットでも、デバッグには役立つこともあると思います。

※実際に役立ちました。

#### evaluate_script / execute_script

evaluate_script や execute_script で、Java Script を実行できます。

`puts page.evaluate_script("1 + 1")` や `page.execute_script("some_function();")` などと実行できます。

evaluate_script と execute_script の違いは戻り値を返すかどうかです。evaluate_script は戻り値を返しますが、execute_script は返しません。

## dbscope オプション

SHIRASAGI は RSpec を拡張しており、spec ファイルの先頭の `describe` に `dbscope` というオプションを指定できます。
`dbscope` オプションの意味は:

* example: テストを実行する毎にデータベースを初期化します。
* context: spec ファイル毎にデータベースを初期化します。context が規定値です。

### 例: `dbscope` オプションに `context` を指定

```ruby
describe Cms::User, dbscope: :context do
  subject(:model) { Cms::User }
  subject(:factory) { :ss_user }

  it_behaves_like "mongoid#save"
  it_behaves_like "mongoid#find"
end
```

### 例: `dbscope` オプションに `example` を指定

```ruby
describe Cms::User, dbscope: :example do
  subject(:model) { Cms::User }
  subject(:factory) { :ss_user }

  it_behaves_like "mongoid#save"
  it_behaves_like "mongoid#find"
end
```

### ログ

データベースを初期化すると、次のようなログを記録します。

```
clean database at #{inspect}
```

`inspect` の部分には、テストクラス名が入ります。

## 新規作成 spec

今後、新規作成する spec では、`dbscope` オプションに `example` を指定してください。
テストがより堅牢になり、安定します。
