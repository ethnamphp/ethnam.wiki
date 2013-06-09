2013/6/9時点の差分

git diff --stat  cheese develop 
```
 bin/ethna_run_test.sh                          |   0
 class/ActionForm.php                           | 816 +++++++++++++++----------
 class/AppManager.php                           |  28 +-
 class/Backend.php                              |  30 +-
 class/ClassFactory.php                         | 112 ++--
 class/Config.php                               |  48 +-
 class/Controller.php                           |  10 +-
 class/DB/ADOdb.php                             |  34 +-
 class/Error.php                                |   5 +-
 class/I18N.php                                 | 331 ++++++++--
 class/Logger.php                               |  46 +-
 class/Plugin.php                               | 274 ++++-----
 class/Plugin/Abstract.php                      | 167 ++++-
 class/Plugin/Cachemanager.php                  | 136 ++---
 class/Plugin/Cachemanager/Localfile.php        | 115 ++--
 class/Plugin/Cachemanager/Memcache.php         | 209 ++++---
 class/Plugin/Cachemanager/Memcached.php        | 276 +++++++++
 class/Plugin/Csrf.php                          |  78 +--
 class/Plugin/Csrf/Session.php                  |  53 +-
 class/Plugin/Filter.php                        |   6 +-
 class/Plugin/Generator.php                     |  44 +-
 class/Plugin/Generator/Action.php              |  26 +-
 class/Plugin/Generator/ActionTest.php          |  19 +-
 class/Plugin/Generator/AppManager.php          |  18 +-
 class/Plugin/Generator/AppObject.php           |  11 +-
 class/Plugin/Generator/CreatePlugin.php        | 144 +++++
 class/Plugin/Generator/EntryPoint.php          |  17 +-
 class/Plugin/Generator/I18n.php                | 553 +++++++++++++++++
 class/Plugin/Generator/Project.php             | 162 +++--
 class/Plugin/Generator/Template.php            |  36 +-
 class/Plugin/Generator/Test.php                |  27 +-
 class/Plugin/Generator/View.php                |  15 +-
 class/Plugin/Generator/ViewTest.php            |  15 +-
 class/Plugin/Handle/AddAction.php              |  10 +-
 class/Plugin/Handle/AddActionTest.php          |  11 +-
 class/Plugin/Handle/AddAppManager.php          |   5 +-
 class/Plugin/Handle/AddAppObject.php           |   7 +-
 class/Plugin/Handle/AddEntryPoint.php          |  13 +-
 class/Plugin/Handle/AddProject.php             |  55 +-
 class/Plugin/Handle/AddTest.php                |  21 +-
 class/Plugin/Handle/AddViewTest.php            |  11 +-
 class/Plugin/Handle/ClearCache.php             |  31 +-
 class/Plugin/Handle/CreatePlugin.php           | 108 ++++
 class/Plugin/Handle/I18n.php                   |  96 +++
 class/Plugin/Handle/MakePluginPackage.php      | 261 ++++----
 class/Plugin/Handle/PearLocal.php              |  35 +-
 class/Plugin/Logwriter.php                     |  88 ++-
 class/Plugin/Logwriter/Alertmail.php           |  27 +-
 class/Plugin/Logwriter/Default.php             |   5 +-
 class/Plugin/Logwriter/Echo.php                |  11 +-
 class/Plugin/Logwriter/File.php                |  49 +-
 class/Plugin/Logwriter/Syslog.php              |  17 +-
 class/Plugin/Smarty/SmartyPlugin.php           | 310 ----------
 class/Plugin/Smarty/block.form.php             |  98 +++
 class/Plugin/Smarty/function.form_input.php    |  76 +++
 class/Plugin/Smarty/function.message.php       |   2 +-
 class/Plugin/Smarty/modifier.checkbox.php      |  24 +
 class/Plugin/Smarty/modifier.form_value.php    |   2 +-
 class/Plugin/Smarty/modifier.truncate_i18n.php |  32 +
 class/Plugin/Smarty/modifier.unique.php        |  49 ++
 class/Plugin/Smarty/modifier.wordwrap_i18n.php |  54 ++
 class/Plugin/Urlhandler.php                    |   6 -
 class/Plugin/Validator.php                     |  73 +--
 class/Plugin/Validator/Custom.php              |  21 +-
 class/Plugin/Validator/File.php                |  58 +-
class/Plugin/Filter.php                        |   6 +-
 class/Plugin/Generator.php                     |  44 +-
 class/Plugin/Generator/Action.php              |  26 +-
 class/Plugin/Generator/ActionTest.php          |  19 +-
 class/Plugin/Generator/AppManager.php          |  18 +-
 class/Plugin/Generator/AppObject.php           |  11 +-
 class/Plugin/Generator/CreatePlugin.php        | 144 +++++
 class/Plugin/Generator/EntryPoint.php          |  17 +-
 class/Plugin/Generator/I18n.php                | 553 +++++++++++++++++
 class/Plugin/Generator/Project.php             | 162 +++--
 class/Plugin/Generator/Template.php            |  36 +-
 class/Plugin/Generator/Test.php                |  27 +-
 class/Plugin/Generator/View.php                |  15 +-
 class/Plugin/Generator/ViewTest.php            |  15 +-
 class/Plugin/Handle/AddAction.php              |  10 +-
 class/Plugin/Handle/AddActionTest.php          |  11 +-
 class/Plugin/Handle/AddAppManager.php          |   5 +-
 class/Plugin/Handle/AddAppObject.php           |   7 +-
 class/Plugin/Handle/AddEntryPoint.php          |  13 +-
 class/Plugin/Handle/AddProject.php             |  55 +-
 class/Plugin/Handle/AddTest.php                |  21 +-
 class/Plugin/Handle/AddViewTest.php            |  11 +-
 class/Plugin/Handle/ClearCache.php             |  31 +-
 class/Plugin/Handle/CreatePlugin.php           | 108 ++++
 class/Plugin/Handle/I18n.php                   |  96 +++
 class/Plugin/Handle/MakePluginPackage.php      | 261 ++++----
 class/Plugin/Handle/PearLocal.php              |  35 +-
 class/Plugin/Logwriter.php                     |  88 ++-
 class/Plugin/Logwriter/Alertmail.php           |  27 +-
 class/Plugin/Logwriter/Default.php             |   5 +-
 class/Plugin/Logwriter/Echo.php                |  11 +-
 class/Plugin/Logwriter/File.php                |  49 +-
 class/Plugin/Logwriter/Syslog.php              |  17 +-
 class/Plugin/Smarty/SmartyPlugin.php           | 310 ----------
 class/Plugin/Smarty/block.form.php             |  98 +++
 class/Plugin/Smarty/function.form_input.php    |  76 +++
 class/Plugin/Smarty/function.message.php       |   2 +-
 class/Plugin/Smarty/modifier.checkbox.php      |  24 +
 class/Plugin/Smarty/modifier.form_value.php    |   2 +-
 class/Plugin/Smarty/modifier.truncate_i18n.php |  32 +
 class/Plugin/Smarty/modifier.unique.php        |  49 ++
 class/Plugin/Smarty/modifier.wordwrap_i18n.php |  54 ++
 class/Plugin/Urlhandler.php                    |   6 -
 class/Plugin/Validator.php                     |  73 +--
 class/Plugin/Validator/Custom.php              |  21 +-
 class/Plugin/Validator/File.php                |  58 +-
 class/Plugin/Validator/Max.php                 |  64 +-
 class/Plugin/Validator/Mbregexp.php            |  23 +-
 class/Plugin/Validator/Mbstrmax.php            |  26 +-
 class/Plugin/Validator/Mbstrmin.php            |   4 +-
 class/Plugin/Validator/Min.php                 |  64 +-
 class/Plugin/Validator/Regexp.php              |  21 +-
 class/Plugin/Validator/Required.php            |  56 +-
 class/Plugin/Validator/Strmax.php              |   4 +-
 class/Plugin/Validator/Strmaxcompat.php        |   4 +-
 class/Plugin/Validator/Strmin.php              |   4 +-
 class/Plugin/Validator/Strmincompat.php        |   6 +-
 class/Plugin/Validator/Type.php                |  26 +-
 class/Renderer.php                             |  10 -
 class/Session.php                              | 116 ++--
 class/UnitTestManager.php                      |   4 +-
 class/UrlHandler/Simple.php                    |  32 +-
 class/Util.php                                 |  65 +-
 class/ViewClass.php                            |  79 +--
 83 files changed, 3984 insertions(+), 2151 deletions(-)
```

## 差分の小さい順に並べてみた
```
2 class/Plugin/Smarty/function.message.php
2 class/Plugin/Smarty/modifier.form_value.php
4 class/Plugin/Validator/Mbstrmin.php
4 class/Plugin/Validator/Strmax.php
4 class/Plugin/Validator/Strmaxcompat.php
4 class/Plugin/Validator/Strmin.php
4 class/UnitTestManager.php
5 class/Error.php
5 class/Plugin/Handle/AddAppManager.php
5 class/Plugin/Logwriter/Default.php
6 class/Plugin/Filter.php
6 class/Plugin/Urlhandler.php
6 class/Plugin/Validator/Strmincompat.php
7 class/Plugin/Handle/AddAppObject.php
10 class/Controller.php
10 class/Plugin/Handle/AddAction.php
10 class/Renderer.php
11 class/Plugin/Generator/AppObject.php
```
