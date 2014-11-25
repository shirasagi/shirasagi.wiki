shirasagiは各コンテンツごとにフォルダ分けされています。
今回は新しくブログ用のページを作成するためblogモジュールをshirasagiに追加します。

* app/controllers/blog
* app/models/blog
* app/views/blog
* config/locales/blog
* config/routes/blog

ページを追加するためのロジックをmodel,view,controllerに追加します。

* app/controllers/blog/agents/pages/page_controller.rb
* app/controllers/blog/pages_controller.rb
* app/models/blog/initializer.rb
* app/models/blog/page.rb
* app/views/blog/agents/pages/page/index.html.erb
* app/views/blog/main/_navi.html.erb

更にconfigにlocalesとroutesを追加します。
* config/locales/blog/ja.yml
* config/routes/blog/routes.rb
