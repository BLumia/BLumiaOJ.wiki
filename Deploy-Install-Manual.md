Warning
=======
We don't recommand everyone deploy this OJ before it goes stable. It can be bugs everywhere so just don't deploy it in a formal usage. If you just want have a look, check it out at [Demo Site](http://oj.blumia.cn/BLumiaOJ/). But if you really want to deploy it on your server, here is how.

Fast deploy
===========
since this OJ can use the same DB statue as hustoj, you can just follow the [hustoj installion guide](https://github.com/zhblue/hustoj/tree/master/trunk/install) to install hustoj and replace all the files inside ` /var/www/html/JudgeOnline ` with the files inside BLumiaOJ repo. after that, duplicate ` ./include/config.sample.php ` as  ` ./include/config.php ` and edit this config file to make sure the database information and problem folder path is correct, then everything is done.

You can also take a look at [This repo](https://github.com/BLumia/BLumiaOJ-Installation-Helper) for install reference.

Judger?
=======
BLumiaOJ is planning to create a new judge system but now BLumiaOJ only have a front-end interface. it can works with hustoj's judge system, you can also try [FreeJudger](https://github.com/NsLib/FreeJudger) or any other judge system which can work with hustoj if you like.

Requirement
===========
BLumiaOJ need php with pdo extension support to run. you can also deploy it on a cloud app engine and run a judger on another server if you like. Since i am not finished the OJ development, i can't promise anything can work correctly.
If you want to taking part in front-end development, you can just download [usbwebserver](http://www.usbwebserver.net/en/download.php) and place ` webframe ` folder to the right place and begin your work :P

FAQ:
===
 - Q: When can i get a stable release?
<br/> A: really fast, just like Flash.
 - Q: So What's the Plate ... Number?
<br/> A: 29 THD 03 