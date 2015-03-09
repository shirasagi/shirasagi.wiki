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

## 新規作成 spec

今後、新規作成する spec では、`dbscope` オプションに `example` を指定してください。
テストがより堅牢になり、安定します。
