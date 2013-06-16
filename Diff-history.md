## 2013/6/17の差分
```
% git diff develop_merged develop_merged^ --stat
 class/ActionForm.php                        | 265 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------
 class/Plugin.php                            | 155 ++++++++++++++++++++++++++++++++++++++++++++++++++------------------------------------------
 class/Plugin/Smarty/block.form.php          |  45 +++++++++++++++++++--------
 class/Plugin/Smarty/function.form_input.php |  21 ++++++++++---
 4 files changed, 343 insertions(+), 143 deletions(-)
```

## 2013/6/16時点の差分
```
 class/ActionForm.php                        | 265 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------
 class/Plugin.php                            | 154 +++++++++++++++++++++++++++++++++++++++++++++++++++-----------------------------------------
 class/Plugin/Smarty/block.form.php          |  47 +++++++++++++++++++++-------
 class/Plugin/Smarty/function.form_input.php |  22 +++++++++++---
 class/Plugin/Smarty/modifier.checkbox.php   |  11 ++++---
 class/Plugin/Smarty/modifier.unique.php     |   4 +--
 class/Plugin/Validator/Max.php              |  38 ++++++++++++++++++-----
 class/Plugin/Validator/Mbregexp.php         |   4 ++-
 class/Plugin/Validator/Min.php              |  37 +++++++++++++++++-----
 class/Util.php                              |  13 ++++++--
 class/ViewClass.php                         |   5 +--
 11 files changed, 429 insertions(+), 171 deletions(-)
```


```
 class/ActionForm.php                        | 265 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------
 class/ClassFactory.php                      |   3 +-
 class/Plugin.php                            | 156 ++++++++++++++++++++++++++++++++++++++++++++++++++++-----------------------------------------
 class/Plugin/Smarty/block.form.php          |  47 +++++++++++++++++++++-------
 class/Plugin/Smarty/function.form_input.php |  22 +++++++++++---
 class/Plugin/Smarty/modifier.checkbox.php   |  11 ++++---
 class/Plugin/Smarty/modifier.unique.php     |   4 +--
 class/Plugin/Validator/Max.php              |  38 ++++++++++++++++++-----
 class/Plugin/Validator/Mbregexp.php         |   4 ++-
 class/Plugin/Validator/Min.php              |  37 +++++++++++++++++-----
 class/Util.php                              |  13 ++++++--
 class/ViewClass.php                         |   5 +--
 12 files changed, 432 insertions(+), 173 deletions(-)
```

## 2013/6/15時点の差分
```
 class/ActionForm.php                        | 265 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------
 class/ClassFactory.php                      |   3 +-
 class/Plugin.php                            | 220 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------------------------------------
 class/Plugin/Logwriter.php                  |  42 ++++++++++++++-----------
 class/Plugin/Smarty/block.form.php          |  47 +++++++++++++++++++++-------
 class/Plugin/Smarty/function.form_input.php |  22 +++++++++++---
 class/Plugin/Smarty/modifier.checkbox.php   |  11 ++++---
 class/Plugin/Smarty/modifier.unique.php     |   4 +--
 class/Plugin/Validator/Max.php              |  38 ++++++++++++++++++-----
 class/Plugin/Validator/Mbregexp.php         |   4 ++-
 class/Plugin/Validator/Min.php              |  37 +++++++++++++++++-----
 class/Util.php                              |  13 ++++++--
 class/ViewClass.php                         |   5 +--
 13 files changed, 482 insertions(+), 229 deletions(-)
```

```
 class/ActionForm.php                        | 265 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------
 class/ClassFactory.php                      |   3 +-
 class/Plugin.php                            | 222 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-----------------------------------------------------------------
 class/Plugin/Cachemanager/Memcache.php      | 111 +++++++++++++++++++++++++++++++++---------------------------------
 class/Plugin/Csrf.php                       |  78 +++++++++++++++++------------------------------
 class/Plugin/Csrf/Session.php               |  53 +++++++++-----------------------
 class/Plugin/Logwriter.php                  |  42 ++++++++++++++-----------
 class/Plugin/Smarty/block.form.php          |  47 +++++++++++++++++++++-------
 class/Plugin/Smarty/function.form_input.php |  22 +++++++++++---
 class/Plugin/Smarty/modifier.checkbox.php   |  11 ++++---
 class/Plugin/Smarty/modifier.unique.php     |   4 +--
 class/Plugin/Validator/Max.php              |  38 ++++++++++++++++++-----
 class/Plugin/Validator/Mbregexp.php         |   4 ++-
 class/Plugin/Validator/Min.php              |  37 +++++++++++++++++-----
 class/Util.php                              |  13 ++++++--
 class/ViewClass.php                         |   5 +--
 16 files changed, 579 insertions(+), 376 deletions(-)
```

```
 class/ActionForm.php                        | 265 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------
 class/ClassFactory.php                      |   3 +-
 class/Plugin.php                            | 222 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-----------------------------------------------------------------
 class/Plugin/Cachemanager.php               | 136 ++++++++++++++++++++++++++++++++++++++++-----------------------------------------
 class/Plugin/Cachemanager/Localfile.php     |  13 ++++----
 class/Plugin/Cachemanager/Memcache.php      | 111 +++++++++++++++++++++++++++++++++---------------------------------
 class/Plugin/Csrf.php                       |  78 +++++++++++++++++------------------------------
 class/Plugin/Csrf/Session.php               |  53 +++++++++-----------------------
 class/Plugin/Logwriter.php                  |  42 ++++++++++++++-----------
 class/Plugin/Smarty/block.form.php          |  47 +++++++++++++++++++++-------
 class/Plugin/Smarty/function.form_input.php |  22 +++++++++++---
 class/Plugin/Smarty/modifier.checkbox.php   |  11 ++++---
 class/Plugin/Smarty/modifier.unique.php     |   4 +--
 class/Plugin/Validator/Max.php              |  38 ++++++++++++++++++-----
 class/Plugin/Validator/Mbregexp.php         |   4 ++-
 class/Plugin/Validator/Min.php              |  37 +++++++++++++++++-----
 class/Util.php                              |  13 ++++++--
 class/ViewClass.php                         |   5 +--
 18 files changed, 653 insertions(+), 451 deletions(-)
```



## 2013/6/14時点の差分
```
 class/ActionForm.php                        | 395 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------
 class/ClassFactory.php                      |   3 +-
 class/Plugin.php                            | 270 +++++++++++++++++++++++++++++++++++++++++++++++++++++++-----------------------------------------------------
 class/Plugin/Abstract.php                   | 167 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++------
 class/Plugin/Cachemanager.php               | 136 +++++++++++++++++++++++++++----------------------------
 class/Plugin/Cachemanager/Localfile.php     |  45 ++++++++++--------
 class/Plugin/Cachemanager/Memcache.php      | 111 ++++++++++++++++++++++-----------------------
 class/Plugin/Csrf.php                       |  78 ++++++++++++--------------------
 class/Plugin/Csrf/Session.php               |  53 ++++++----------------
 class/Plugin/Generator.php                  |  16 +------
 class/Plugin/Logwriter.php                  |  42 +++++++++--------
 class/Plugin/Smarty/block.form.php          |  47 ++++++++++++++-----
 class/Plugin/Smarty/function.form_input.php |  22 +++++++--
 class/Plugin/Smarty/modifier.checkbox.php   |  11 +++--
 class/Plugin/Smarty/modifier.unique.php     |   4 +-
 class/Plugin/Validator.php                  |  39 +++-------------
 class/Plugin/Validator/Max.php              |  38 ++++++++++++----
 class/Plugin/Validator/Mbregexp.php         |   4 +-
 class/Plugin/Validator/Min.php              |  37 +++++++++++----
 class/Util.php                              |  13 ++++--
 class/ViewClass.php                         |  66 ++++++++++++---------------
 21 files changed, 950 insertions(+), 647 deletions(-)
```


## 2013/6/13時点の差分
```
% ./compare
 class/ActionForm.php                           | 395 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++------------------------------------------------
 class/ClassFactory.php                         | 101 +++++++++++++++++++++++++---------------
 class/Logger.php                               |  46 +++++++++---------
 class/Plugin.php                               | 270 ++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------------------------
 class/Plugin/Abstract.php                      | 167 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++------
 class/Plugin/Cachemanager.php                  | 136 +++++++++++++++++++++++++++---------------------------
 class/Plugin/Cachemanager/Localfile.php        |  45 ++++++++++--------
 class/Plugin/Cachemanager/Memcache.php         | 111 ++++++++++++++++++++++----------------------
 class/Plugin/Csrf.php                          |  78 +++++++++++--------------------
 class/Plugin/Csrf/Session.php                  |  53 ++++++---------------
 class/Plugin/Generator.php                     |  16 +------
 class/Plugin/Logwriter.php                     |  42 +++++++++--------
 class/Plugin/Smarty/SmartyPlugin.php           | 310 -------------------------------------------------------------------------------------------------------------------------
 class/Plugin/Smarty/block.form.php             |  98 +++++++++++++++++++++++++++++++++++++++
 class/Plugin/Smarty/function.form_input.php    |  76 ++++++++++++++++++++++++++++++
 class/Plugin/Smarty/modifier.checkbox.php      |  24 ++++++++++
 class/Plugin/Smarty/modifier.truncate_i18n.php |  32 +++++++++++++
 class/Plugin/Smarty/modifier.unique.php        |  49 ++++++++++++++++++++
 class/Plugin/Smarty/modifier.wordwrap_i18n.php |  54 ++++++++++++++++++++++
 class/Plugin/Validator.php                     |  39 +++-------------
 class/Plugin/Validator/Max.php                 |  38 +++++++++++----
 class/Plugin/Validator/Mbregexp.php            |   4 +-
 class/Plugin/Validator/Min.php                 |  37 +++++++++++----
 class/Session.php                              | 118 +++++++++++++++++++++++++++++++----------------
 class/Util.php                                 |  13 ++++--
 class/ViewClass.php                            |  66 ++++++++++++--------------
 26 files changed, 1383 insertions(+), 1035 deletions(-)
```

## 2013/6/12時点の差分
```
% ./compare
 class/ActionForm.php                           | 811 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------------------------------------------------------
 class/ClassFactory.php                         | 101 ++++++++++++--------
 class/I18N.php                                 | 331 +++++++++++++++++++++++++++++++++++++++++++++++++++------------
 class/Logger.php                               |  46 ++++-----
 class/Plugin.php                               | 270 ++++++++++++++++++++++++++--------------------------
 class/Plugin/Abstract.php                      | 167 +++++++++++++++++++++++++++++---
 class/Plugin/Cachemanager.php                  | 136 +++++++++++++-------------
 class/Plugin/Cachemanager/Localfile.php        |  45 +++++----
 class/Plugin/Cachemanager/Memcache.php         | 111 +++++++++++-----------
 class/Plugin/Csrf.php                          |  78 ++++++---------
 class/Plugin/Csrf/Session.php                  |  53 +++--------
 class/Plugin/Generator.php                     |  16 +---
 class/Plugin/Logwriter.php                     |  42 ++++----
 class/Plugin/Smarty/SmartyPlugin.php           | 310 -----------------------------------------------------------
 class/Plugin/Smarty/block.form.php             |  98 +++++++++++++++++++
 class/Plugin/Smarty/function.form_input.php    |  76 +++++++++++++++
 class/Plugin/Smarty/modifier.checkbox.php      |  24 +++++
 class/Plugin/Smarty/modifier.truncate_i18n.php |  32 +++++++
 class/Plugin/Smarty/modifier.unique.php        |  49 ++++++++++
 class/Plugin/Smarty/modifier.wordwrap_i18n.php |  54 +++++++++++
 class/Plugin/Validator.php                     |  73 +++++---------
 class/Plugin/Validator/Custom.php              |  21 ++--
 class/Plugin/Validator/File.php                |  58 ++++++------
 class/Plugin/Validator/Max.php                 |  64 +++++++++----
 class/Plugin/Validator/Mbregexp.php            |  23 ++---
 class/Plugin/Validator/Mbstrmax.php            |  26 +++--
 class/Plugin/Validator/Min.php                 |  64 ++++++++-----
 class/Plugin/Validator/Regexp.php              |  21 ++--
 class/Plugin/Validator/Required.php            |  56 +++++------
 class/Plugin/Validator/Type.php                |  26 ++---
 class/Session.php                              | 118 +++++++++++++++--------
 class/Util.php                                 |  13 ++-
 class/ViewClass.php                            |  66 ++++++-------
 33 files changed, 2017 insertions(+), 1462 deletions(-)
```

## 2013/6/9時点の差分

git diff --stat  cheese develop 
```
 class/ActionForm.php                           | 813 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++--------------------------------------------------------------------------
 class/AppManager.php                           |  28 +++----
 class/Backend.php                              |  30 +++----
 class/ClassFactory.php                         | 101 ++++++++++++++---------
 class/I18N.php                                 | 331 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++--------------
 class/Logger.php                               |  46 +++++------
 class/Plugin.php                               | 270 +++++++++++++++++++++++++++++++------------------------------
 class/Plugin/Abstract.php                      | 167 ++++++++++++++++++++++++++++++++++----
 class/Plugin/Cachemanager.php                  | 136 +++++++++++++++----------------
 class/Plugin/Cachemanager/Localfile.php        | 115 ++++++++++++++------------
 class/Plugin/Cachemanager/Memcache.php         | 209 ++++++++++++++++++++++++-----------------------
 class/Plugin/Cachemanager/Memcached.php        | 276 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 class/Plugin/Csrf.php                          |  78 +++++++-----------
 class/Plugin/Csrf/Session.php                  |  53 ++++--------
 class/Plugin/Generator.php                     |  44 ++++------
 class/Plugin/Generator/Action.php              |  26 ++----
 class/Plugin/Generator/ActionTest.php          |  19 +++--
 class/Plugin/Generator/AppManager.php          |  18 ++---
 class/Plugin/Generator/CreatePlugin.php        | 144 +++++++++++++++++++++++++++++++++
 class/Plugin/Generator/EntryPoint.php          |  17 ++--
 class/Plugin/Generator/I18n.php                | 553 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 class/Plugin/Generator/Project.php             | 162 +++++++++++++++++++++++++++----------
 class/Plugin/Generator/Template.php            |  36 ++++-----
 class/Plugin/Generator/Test.php                |  27 +++----
 class/Plugin/Generator/View.php                |  15 ++--
 class/Plugin/Generator/ViewTest.php            |  15 ++--
 class/Plugin/Handle/AddActionTest.php          |   2 +-
 class/Plugin/Handle/AddEntryPoint.php          |  13 ++-
 class/Plugin/Handle/AddProject.php             |  55 ++++++++++---
 class/Plugin/Handle/AddTest.php                |  21 +++--
 class/Plugin/Handle/AddViewTest.php            |  11 ++-
 class/Plugin/Handle/ClearCache.php             |  31 ++-----
 class/Plugin/Handle/CreatePlugin.php           | 108 +++++++++++++++++++++++++
 class/Plugin/Handle/I18n.php                   |  96 ++++++++++++++++++++++
 class/Plugin/Handle/MakePluginPackage.php      | 261 +++++++++++++++++++++++++++--------------------------------
 class/Plugin/Handle/PearLocal.php              |  35 ++++----
 class/Plugin/Logwriter.php                     |  88 ++++++++++----------
 class/Plugin/Logwriter/Alertmail.php           |  27 +++----
 class/Plugin/Logwriter/File.php                |  48 +++++------
 class/Plugin/Logwriter/Syslog.php              |  17 ++--
 class/Plugin/Smarty/SmartyPlugin.php           | 310 ----------------------------------------------------------------------
 class/Plugin/Smarty/block.form.php             |  98 ++++++++++++++++++++++
 class/Plugin/Smarty/function.form_input.php    |  76 +++++++++++++++++
 class/Plugin/Smarty/modifier.checkbox.php      |  24 ++++++
 class/Plugin/Smarty/modifier.truncate_i18n.php |  32 ++++++++
 class/Plugin/Smarty/modifier.unique.php        |  49 +++++++++++
 class/Plugin/Smarty/modifier.wordwrap_i18n.php |  54 +++++++++++++
 class/Plugin/Validator.php                     |  73 ++++++-----------
 class/Plugin/Validator/Custom.php              |  21 +++--
 class/Plugin/Validator/File.php                |  58 +++++++------
 class/Plugin/Validator/Max.php                 |  64 ++++++++++-----
 class/Plugin/Validator/Mbregexp.php            |  23 +++---
 class/Plugin/Validator/Mbstrmax.php            |  26 +++---
 class/Plugin/Validator/Min.php                 |  64 ++++++++++-----
 class/Plugin/Validator/Regexp.php              |  21 +++--
 class/Plugin/Validator/Required.php            |  56 ++++++-------
 class/Plugin/Validator/Type.php                |  26 +++---
 class/Session.php                              | 118 +++++++++++++++++----------
 class/UrlHandler/Simple.php                    |  32 +++++++-
 class/Util.php                                 |  13 ++-
 class/ViewClass.php                            |  66 +++++++--------
 61 files changed, 3814 insertions(+), 2032 deletions(-)
```
