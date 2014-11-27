shirasagiのソースコードは各コンテンツごとにフォルダ分けされています。

この項では新しくブログ用のページを作成するためblogモジュールをshirasagiに追加します。

* app/controllers/blog
* app/models/blog
* app/views/blog
* config/locales/blog
* config/routes/blog

以下、
[各ロジック](https://github.com/itowtips/shirasagi/commit/4ecb0112ea99408d1bccb39ecbbf644b839c893f)
を追加します。

## model
* [app/models/blog/initializer.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/models/blog/initializer.rb)

```ruby
module Blog
  class Initializer
    Cms::Node.plugin "blog/page"

  end
end
```

* [app/models/blog/page.rb](https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/models/blog/page.rb)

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
* [app/views/blog/agents/pages/page/index.html.erb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/views/blog/agents/pages/page/index.html.erb)

```ruby
<%= render file: "cms/agents/pages/page/index" %>
```

* [app/views/blog/main/_navi.html.erb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/views/blog/main/_navi.html.erb)

```ruby
<%= node_navi do %>

<nav class="sub-menu">
  <header><h1><%= t "modules.blog" %></h1></header>
  <div>
    <%= link_to :"blog.page", blog_pages_path, class: "icon-page" %>
  </div>
</nav>

<% end %>
```

## controller
* [app/controllers/blog/agents/pages/page_controller.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/controllers/blog/agents/pages/page_controller.rb)

```ruby
class Blog::Agents::Pages::PageController < ApplicationController
  include Cms::PageFilter::View
end
```

* [app/controllers/blog/pages_controller.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/app/controllers/blog/pages_controller.rb)

```ruby
class Blog::PagesController < ApplicationController
  include Cms::BaseFilter
  include Cms::PageFilter
  include Workflow::PageFilter

  model Blog::Page

  append_view_path "app/views/cms/pages"
  navi_view "blog/main/navi"

  private
    def fix_params
      { cur_user: @cur_user, cur_site: @cur_site, cur_node: @cur_node }
    end

  #public
    # Cms::PageFilter
end
```

## config
* [config/locales/blog/ja.yml]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/config/locales/blog/ja.yml)

```yml
ja:
  blog:
    page: ブログページ

  modules:
    blog: ブログ
```

* [config/routes/blog/routes.rb]
(https://github.com/itowtips/shirasagi/blob/4ecb0112ea99408d1bccb39ecbbf644b839c893f/config/routes/blog/routes.rb)

```ruby
SS::Application.routes.draw do

  Blog::Initializer

  concern :deletion do
    get :delete, on: :member
  end

  content "blog" do
    get "/" => redirect { |p, req| "#{req.path}/pages" }, as: :main
    resources :pages, concerns: :deletion
  end

  page "blog" do
    get "page/:filename.:format" => "public#index", cell: "pages/page"
  end

end
```

ここまでで、フォルダー配下にてモジュールからブログが選択可能になり、
新規作成で新しい形式のページ作成がおこなえます。

