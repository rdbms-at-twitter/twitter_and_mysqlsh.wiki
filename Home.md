Demo Script at 2016/05/10

Please change user name and password in following scripts.
------------------------------------------------------------------------
1) Create a Sample Table for Importing Data from Twitter API
------------------------------------------------------------------------
`Create Table: CREATE TABLE `X_PYTHON` (`
  ``doc` json DEFAULT NULL,`
  ``_id` varchar(32) GENERATED ALWAYS AS (json_unquote(json_extract(`doc`,'$._id'))) STORED NOT NULL,`
  ``name` varchar(64) GENERATED ALWAYS AS (json_unquote(json_extract(`doc`,'$.user.name'))) STORED,`
  ``text` varchar(512) GENERATED ALWAYS AS (json_unquote(json_extract(`doc`,'$.text'))) STORED,`
  `UNIQUE KEY `_id` (`_id`),`
  `KEY `idx_name` (`name`)`
`) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4`

------------------------------------------------------------------------
2) Create python file ( demo_python_twitter.py )
------------------------------------------------------------------------
`# coding: utf-8`

`print "======================================================"`
`print "MySQL5.7.12 Basic CRUD Operations by Python"`
`print "MySQL Innovation Daysデモ"`
`print "======================================================"`

`from requests_oauthlib import OAuth1Session`
`import json`
`import mysqlx`

`##############################################################`
`#    This section is just used for my private account.`
`##############################################################`

`api_key      = "Please put your own"`
`api_secret   = "Please put your own"`
`token        = "Please put your own"`
`token_secret = "Please put your own"`

`##############################################################`
`#    This section is API and Auth.`
`##############################################################`

`url = "https://api.twitter.com/1.1/statuses/home_timeline.json"`
`params = {'count':'100',}`

`auth = OAuth1Session(api_key, api_secret, token, token_secret)`
`res = auth.get(url, params = params)`

`##############################################################`
`#     Connect Session to the MySQL Instance.`
`##############################################################`

`if res.status_code == 200: # In case of successfully connect to API`

 `mySession = mysqlx.getSession({`
 `'host': 'localhost', 'port': 33060,`
 `'dbUser': 'demo_user', 'dbPassword': 'password'} )`
 `myDb = mySession.getSchema('NEW57')`


`### Create a new collection 'my_collection' ###`
`### This section is turned off for demo.    ###`
`# myColl = myDb.createCollection('X_PYTHON')`


`### Insert documents ###`

 `timeline = json.loads(res.text)`
 `for tweet in timeline:`
   `myDb.X_PYTHON.add(tweet).execute()`
`#  myDb.X_PYTHON.add(tweet).executeAsync() # ASYNCはmysqlshでは対象外.`
`#  print(tweet["text"])`


`####################################################`
`###         Drop the collection(Table)`
`####################################################`
`# mySession.dropCollection('NEW57','X_PYTHON')`

`else: # 失敗した場合`
        `print ("Error: %d" % req.status_code)`

------------------------------------------------------------------------
3) Please Execute the Script through mysqlsh 
------------------------------------------------------------------------
`mysqlsh --py < demo_python_twitter.py`

------------------------------------------------------------------------
4) You can find who is the most active user in twitter.
------------------------------------------------------------------------
`echo "select name,count(name) from X_PYTHON group by name order by count(name) desc limit 10;" | mysqlsh -u demo_user -ppassword --sql --schema=NEW57`