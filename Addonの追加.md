前項にて作成したブログ形式ページはCMS標準のAddonをincludeしているため、
Editorによる本文入力や、ファイルの添付が行える状態となっています。

ページの入力項目を増やす等、独自の拡張を行う場合にはAddonを使うと便利です。

この項目ではシンプルな天気と日付表示Addonを作成し、ページに追加します。

以下、
[各ロジック](https://github.com/itowtips/shirasagi/commit/36b77824f4cac8707fd243438adbf7df3809e4f8)
を追加します。

## model
* [app/models/blog/addon.rb](https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/models/blog/addon.rb)
* [app/models/blog/page.rb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/models/blog/page.rb)

## view
* [app/views/blog/agents/addons/weather/_form.html.erb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/views/blog/agents/addons/weather/_form.html.erb)

* [app/views/blog/agents/addons/weather/_show.html.erb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/views/blog/agents/addons/weather/_show.html.erb)

* [app/views/blog/agents/addons/weather/view/index.html.erb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/views/blog/agents/addons/weather/view/index.html.erb)

## config
* [config/locales/blog/ja.yml]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/config/locales/blog/ja.yml)
