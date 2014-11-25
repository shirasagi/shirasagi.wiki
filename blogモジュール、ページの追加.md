shirasagiのソースコードは各コンテンツ、機能ごとにフォルダ分けされています。

今回は新しくブログ用のページを作成するためblogモジュールをshirasagiに追加します。

* app/controllers/blog
* app/models/blog
* app/views/blog
* config/locales/blog
* config/routes/blog

以下、
[各ロジック](https://github.com/itowtips/shirasagi/commit/157c0831722cbeeec1dfb988b0997905f8764124)
を追加します。

## model
* app/models/blog/initializer.rb
* app/models/blog/page.rb

## view
* app/views/blog/agents/pages/page/index.html.erb
* app/views/blog/main/_navi.html.erb

## controller
* app/controllers/blog/agents/pages/page_controller.rb
* app/controllers/blog/pages_controller.rb

## config
* config/locales/blog/ja.yml
* config/routes/blog/routes.rb

ここまでで、フォルダー配下にてモジュールからブログが選択可能になり、
新規作成で新しい形式のページ作成がおこなえます。

