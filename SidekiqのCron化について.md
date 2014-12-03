[ondrejbartas/sidekiq-cron](https://github.com/ondrejbartas/sidekiq-cron)

を参照すると良いかもしれません．詳しい使い方は知りませんがこれを用いてcron的に動いているものはあります．

```ruby
Sidekiq::Cron::Job.load_from_hash(
  {
    'name': {
      'cron': '* * * * *',
      'class': MyWorker,
      'queue': 'default: 2',
    }
  }
)
```

みたいに作れると思います．

## 参考

* [ccc_privacy_crawler/sidekiq-cron.rb at master · sue445/ccc_privacy_crawler](https://github.com/sue445/ccc_privacy_crawler/blob/master/lib/initializers/sidekiq-cron.rb)
* [ccc_privacy_crawler/sidekiq-cron.yml at master · sue445/ccc_privacy_crawler](https://github.com/sue445/ccc_privacy_crawler/blob/master/config/sidekiq-cron.yml)