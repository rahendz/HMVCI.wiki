![HMVCI framwork](https://github.com/rahendz/hmvci/blob/master/application/includes/assets/images/hmvci-logo.png)
# Welcome to HMVCI Wiki!

Hierarchical MVC with customized Codeigniter based on Official v2.2.x, if you're using CI version 3.x then i'm not recommended using my hmvci. My Hmvci for CI version 3.x is still under developing.

## Installation / Setup
1.  Download HMVCI (codeigniter core system excluded)
2.  Download Codeigniter core system v2.x from official site (recommended to use v2.2.5 or below instead)
3.  Put system folder from Official Codeigniter inside HMVCI folder or else, just make sure *SYSTEM_PATH* in `index-sample.php` are pointing to it.
4.  in root directory, rename `index-sample.php` into `index.php`
5.  in `application/config` directory, rename `config-sample.php` and `database-sample.php` into `config.php` and `database.php`
6.  Done!

## Running the engine
Overall it still codeigniter, so you still able to use the 100% codeigniter style code.

1.  Since you have complete installation, it should works fine. Just access the home url or the sample controller
2.  By default the controller route is set to basic at `application/controller/basic.php`
3.  Accessing home url `(http://localhost/index.php)` will show the `basic_message.php` that stored at `application/views`.
4. To show the modular works just accesing the welcome page `(http://localhost/index.php/welcome)`, it will call the welcome controller which stored at `application/modules/welcome/controller/welcome.php`

Basically, the url segment are identical with codeigniter structure. I only got small custom on it, while the original codeigniter first segment pointing to directory or direct controller class under `application/controllers` folder, my custom also search it under `modules` directory.