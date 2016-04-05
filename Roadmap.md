- Synchronize tweets collected and trained for not classify tweets already trained

  - The **old version** used two files (file1.json with some tweets already classified and file2.json with many tweets to be classified). The **current version** load all files from "collected folder" to be _classified_ and _predicate_ (WRONG LOGIC).

- Trigger a thread to collect tweets in real time

  - In old version I collect directly from [twitter stream](https://github.com/fernandopso/mining-svm-tfidf/blob/9fe91ea205c67db34eb61bc059dd375cd49f8eac/collect/Collect.py) and now i use [Tweetpy](https://github.com/tweepy/tweepy).

  - [Tweetpy](https://github.com/tweepy/tweepy) collect only 15 tweets per request

