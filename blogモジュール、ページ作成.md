shirasagiのソースコードは各コンテンツごとにフォルダ分けされています。

この項では新しくブログ用のページを作成するためblogモジュールをshirasagiに追加します。

* app/controllers/blog
* app/models/blog
* app/views/blog
* config/locales/blog
* config/routes/blog

<iframe>
</iframe>

以下、
[各ロジック](https://github.com/itowtips/shirasagi/commit/4ecb0112ea99408d1bccb39ecbbf644b839c893f)
を追加します。

## model
* [app/models/blog/initializer.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/models/blog/initializer.rb)
* [app/models/blog/page.rb](https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/models/blog/page.rb)

## view
* [app/views/blog/agents/pages/page/index.html.erb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/views/blog/agents/pages/page/index.html.erb)
* [app/views/blog/main/_navi.html.erb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/views/blog/main/_navi.html.erb)

## controller
* [app/controllers/blog/agents/pages/page_controller.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/controllers/blog/agents/pages/page_controller.rb)
* [app/controllers/blog/pages_controller.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/controllers/blog/pages_controller.rb)

## config
* [config/locales/blog/ja.yml]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/config/locales/blog/ja.yml)
* [config/routes/blog/routes.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/config/routes/blog/routes.rb)

ここまでで、フォルダー配下にてモジュールからブログが選択可能になり、
新規作成で新しい形式のページ作成がおこなえます。

