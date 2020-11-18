管理画面のREST機能を利用して外部プログラムから記事を投稿するサンプルです。

以下の流れで処理を行います。
- CSRFトークンを取得する
- ログインする
- 記事一覧を取得する
- 記事を投稿する

要点としては、
- URL.json にアクセスしてレスポンスを JSON 形式で取得
- 新しいセッションIDを引き継ぐ(nginx)
- ログイン成功時のリダイレクトを無視する

### Rubyサンプルプログラム

```ruby
require 'rest_client'
require 'json'

class Api
  SITE_URL = "https://demo.ss-proj.org"
  TOKEN_URL = "#{SITE_URL}/.mypage/auth_token.json"
  LOGIN_URL = "#{SITE_URL}/.mypage/login"
  DATA_URL = "#{SITE_URL}/.s1/article146/pages.json"

  def token
    if @cookie
      response = RestClient.get(TOKEN_URL, {cookies: @cookie})
    else
      response = RestClient.get(TOKEN_URL)
    end
    @token = response.headers[:x_csrf_token]
    @cookie = response.cookies
  end

  def login(user, password)
    params = { 'item[email]' => user, 'item[password]' => password }
    headers = { cookies: @cookie, "X-CSRF-Token" => @token }
    RestClient.post(LOGIN_URL, params, headers)
  rescue RestClient::Found => e
    @cookie = e.response.cookies
  end

  def articles
    response = RestClient.get(DATA_URL, {cookies: @cookie})
    @cookie = response.cookies
    response.to_str
  end

  def create_article(page)
    params = { 'item[name]' => page[:name], 'item[basename]' => page[:basename] }
    headers = { cookies: @cookie, "X-CSRF-Token" => @token }
    response = RestClient.post(DATA_URL, params, headers)
    @cookie = response.cookies
  end
end

secret = { user: "admin@example.jp", password: "pass" }

api = Api.new
api.token
api.login(secret[:user], secret[:password])

api.token
articles = JSON.parse(api.articles)
puts "there is #{articles.length} article(s)."

api.create_article(name: '記事タイトル', basename: "filename#{rand(0xffffffff).to_s(36)}")
articles = JSON.parse(api.articles)
puts "there is #{articles.length} article(s)."
```

### PHPサンプルプログラム

```php
<style>
body {
    margin: 20px;
    font-size: 75%; font-family: meiryo;
}
.api-url {
    margin: 10px 0px; padding: 5px 10px; background-color: #555;
    color: #fff; font-weight: bold;
}
.api-request, .api-response {
    overflow-y: auto; max-height: 200px; margin: 10px 0px 10px 20px; padding: 15px;
    border: 1px solid #ddd; background-color: #f7f7f7;
    word-wrap: break-word;
}
.api-request {
	color: #888;
}
.api-response {
    border: 1px solid #aaa;
}
</style>

<?php

$api = new Api();
$api->getToken();
$api->login();
$api->getArticles();
$api->getToken();
$api->createArticle();

class Api {
    
    protected $siteUrl  = "https://demo.ss-proj.org";
    protected $authTokenUrl  = "https://demo.ss-proj.org/.mypage/auth_token";
    protected $loginUrl = "https://demo.ss-proj.org/.mypage/login";
    protected $dataUrl  = "https://demo.ss-proj.org/.s1/article146/pages.json";
    
    protected $token = null;
    protected $http_response_header = null;
    
    public function getToken() {
        return $this->token = $this->request($this->authTokenUrl);
    }
    
    public function login() {
        $data = http_build_query(array(
            'authenticity_token' => $this->token,
            'item[email]'        => 'admin@example.jp',
            'item[password]'     => 'pass',
        ));
        $header = array(
            'Cookie: ' . $this->getHeader("Set-Cookie"),
            'Content-Type: application/x-www-form-urlencoded',
            'Content-Length: ' . strlen($data),
        );
        $context = array(
            'http' => array(
                'method'  => 'POST',
                'header'  => implode("\r\n", $header),
                'content' => $data,
                'max_redirects' => 0,
                'ignore_errors' => 1,
            )
        );
        
        $res = $this->request($this->loginUrl, $context);
    }
    
    public function getArticles() {
        $header = array(
            'Cookie: ' . $this->getHeader("Set-Cookie"),
        );
        $context = array(
            'http' => array(
                'method'  => 'GET',
                'header'  => implode("\r\n", $header),
            )
        );
        
        $res = $this->request($this->dataUrl, $context);
    }
    
    public function createArticle() {
        $data  = http_build_query(array(
            'authenticity_token' => $this->token,
            'item[name]'         => '記事タイトル',
            'item[basename]'     => 'filename' . rand(),
        ));
        $header = array(
            'Cookie: '. $this->getHeader("Set-Cookie"),
            'Content-Type: application/x-www-form-urlencoded',
            'Content-Length: ' . strlen($data),
        );
        $context = array(
            'http' => array(
                'method'  => 'POST',
                'header'  => implode("\r\n", $header),
                'content' => $data,
            )
        );
        
        $res = $this->request($this->dataUrl, $context);
    }
    
    protected function request($url, $context = null) {
        echo '<p class="api-url">' . $url . '</p>';
        echo '<div class="api-request">' . print_r($context, true) . '</div>';
        
        if ($context) $context = stream_context_create($context);
        $http_response_header = null;
        $res = file_get_contents($url, false, $context);
        $this->http_response_header = $http_response_header;
        
        echo '<div class="api-response">' . $res . '</div>';
        return $res;
    }
    
    public function getHeader($name) {
        if (!$this->http_response_header) return null;
        
        $value = null;
        foreach ($this->http_response_header as $header) {
            if (strpos($header, "{$name}:") === 0) {
                $value = preg_replace("/^{$name}: +/", "", $header);
            }
        }
        return $value;
    }
}
```
