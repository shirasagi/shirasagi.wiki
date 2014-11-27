前項にて作成したブログ形式ページはCMS標準のAddonをincludeしているため、
Editorによる本文入力や、ファイルの添付が行える状態となっています。

ページの入力項目を増やす等、独自の拡張を行う場合にはAddonを使うと便利です。

この項目ではシンプルな天気と日付表示Addonを作成し、ページに追加します。

以下、
[各ロジック](https://github.com/itowtips/shirasagi/commit/36b77824f4cac8707fd243438adbf7df3809e4f8)
を追加します。

## model
* [app/models/blog/addon.rb](https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/models/blog/addon.rb)

```ruby
module Blog::Addon
  module Weather
    extend ActiveSupport::Concern
    extend SS::Addon

    set_order 190

    included do
      field :weather, type: String
      permit_params :weather

      public
        def weather_options
          [ ["晴れ", "sunny"], ["曇り", "cloudy"],
            ["雨", "rain"], ["雪", "snow"],
          ]
        end
    end
  end
end
```

* [app/models/blog/page.rb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/models/blog/page.rb)

```ruby
class Blog::Page
  include Cms::Page::Model
  include Cms::Addon::Meta
  include Cms::Addon::Body
  include Cms::Addon::File
  include Cms::Addon::Release
  include Cms::Addon::RelatedPage
  include Category::Addon::Category
  include Workflow::Addon::Approver
  include Blog::Addon::Weather

  before_save :seq_filename, if: ->{ basename.blank? }

  default_scope ->{ where(route: "blog/page") }

  private
    def validate_filename
      (@basename && @basename.blank?) ? nil : super
    end

    def seq_filename
      self.filename = dirname ? "#{dirname}#{id}.html" : "#{id}.html"
    end
end
```

## view
* [app/views/blog/agents/addons/weather/_form.html.erb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/views/blog/agents/addons/weather/_form.html.erb)

```ruby
<dl class="see mod-weather-mark">
  <dt><%= @model.t :weather %></dt>
  <dd><%= f.select :weather, @item.weather_options, include_blank: "" %></dd>
</dl>
```

* [app/views/blog/agents/addons/weather/_show.html.erb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/views/blog/agents/addons/weather/_show.html.erb)

```ruby
<dl class="see mod-event-body">
  <dt><%= @model.t :weather %></dt>
  <dd><%= t("blog.#{@item.weather}") if @item.weather.present? %></dd>
</dl>
```

* [app/views/blog/agents/addons/weather/view/index.html.erb]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/app/views/blog/agents/addons/weather/view/index.html.erb)

```ruby
<p class="released">
  <time datetime="<%= @cur_page.date.to_date %>">
    <%= @cur_page.date.to_date %>
  </time>
  <span class="weather">
    <%= t("blog.#{@cur_page.weather}") if @cur_page.weather.present? %>
  </span>
</p>
```

## config
* [config/locales/blog/ja.yml]
(https://github.com/itowtips/shirasagi/blob/36b77824f4cac8707fd243438adbf7df3809e4f8/config/locales/blog/ja.yml)

```yml
ja:
  blog:
    page: ブログページ
    sunny: ☀
    cloudy: ☁
    rain: ☂
    snow: ☃

  modules:
    blog: ブログ
    addons:
      blog/weather: 今日の天気

  mongoid:
    attributes:
      cms/page/model:
        weather: 天気
```