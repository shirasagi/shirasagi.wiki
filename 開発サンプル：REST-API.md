管理画面のREST機能を利用して外部プログラムから記事を投稿するサンプルです。（なぜかPHP実装）

以下の流れで処理を行います。
- CSRFトークンを取得する
- ログインする
- 記事一覧を取得する
- 記事を投稿する

要点としては、
- URL.json にアクセスしてレスポンスを JSON 形式で取得
- 新しいセッションIDを引き継ぐ(nginx)
- ログイン成功時のリダイレクトを無視する

```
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
$api->createArticle();

class Api {
    
    protected $siteUrl  = "http://demo.ss-proj.org";
    protected $loginUrl = "http://demo.ss-proj.org/.mypage/login";
    protected $dataUrl  = "http://demo.ss-proj.org/.demo/article1/pages.json";
    
    protected $token = null;
    protected $http_response_header = null;
    
    public function getToken() {
        $res = $this->request($this->loginUrl);
        $m = null;
        if (!preg_match('/<input[^>]+name="authenticity_token"[^>]+value="(.*?)"/', $res, $m)) {
            die('token error.');
        }
        return $this->token = $m[1];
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
