- Configure build to container-based infrastructure
 
  - Travis-CI Documentation: [Migrating from legacy to container-based infrastructure](http://docs.travis-ci.com/user/migrating-from-legacy/?utm_source=legacy-notice&utm_medium=banner&utm_campaign=legacy-upgrade)

- Synchronize tweets collected and trained for not classify tweets already trained

  - In old version I use two files, one with some tweets already classified and other with many tweets to be classified.

  - The current loading pick all files collected to be train and predict (BUG)
  

- Trigger a thread to collect tweets in real time

  - In old version I collect directly from [twitter stream](https://github.com/fernandopso/mining-svm-tfidf/blob/9fe91ea205c67db34eb61bc059dd375cd49f8eac/collect/Collect.py) and now i use [Tweetpy](https://github.com/tweepy/tweepy).

  - Tweetpy collect only 15 tweets per request (remember: read code/documentation of [Tweetpy](https://github.com/tweepy/tweepy) to change this)

