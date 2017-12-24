# 有关 git 问题汇总
*  一台电脑同时登陆存在两个git账号时怎么切换使用？

   答：问题不合理。问题想问的是，两个项目想用两个账号提交，这时候只需要针对项目设置邮箱即可。

*  git privateKey 是怎么回事

   答：即 ssh-key。

*  HTTP 和 SSH 有什么不同？为什么 http 也不需要密码？

   1. HTTPS：不管是谁，拿到url随便clone，但是在push的时候需要验证用户名和密码；

   2. SSH：clone的项目你必须是拥有者或者管理员，而且需要在clone前添加SSH Key。SSH 在push的时候，是不需要输入用户名的，如果配置SSH key的时候设置了密码，则需要输入密码的，否则直接是不需要输入密码的。

   3. [https://help.github.com/articles/changing-a-remote-s-url/](https://help.github.com/articles/changing-a-remote-s-url/)

   4. [git之https或http方式设置记住用户名和密码的方法](https://www.cnblogs.com/wish123/p/3937851.html)

   5. [在mac中自动保存git用户名与密码如此简单](http://blog.csdn.net/helin916012530/article/details/49257025)

   6. [Mac下Git清除之前保存的密码](http://blog.csdn.net/sliz/article/details/46582425)

# 什么是 ssh
* [ssh 简介](https://www.ssh.com/ssh/protocol/#sec-Typical-uses-of-the-SSH-protocol)
# 生成私钥
* [生成私钥文档](https://kb.iu.edu/d/aews)
* [把私钥添加到git仓库](https://www.cnblogs.com/Zing/p/5799726.html)
# git / gitlab / github
* [What's the difference between Git, GitLab and GitHub ](https://collab.sesync.org/sites/support/Frequently%20Asked%20Questions/What%27s%20the%20difference%20between%20Git,%20GitLab%20and%20GitHub.aspx)
* 解决 contribution 中不显示的问题

  [有关提交邮箱地址](https://help.github.com/articles/about-commit-email-addre_s_/)

  [给github添加邮箱，可解决贡献值显示问题](https://help.github.com/articles/adding-an-email-address-to-your-gith_ub-account/)

* 解决不同项目用不同账号提交的问题

  [点击这里-英文](https://help.github.com/articles/setting-your-commit-email-address-in-git/)

  [点击这里-中文](https://www.jianshu.com/p/d3f80a1246d6)

# 脚手架工具 vue-cli 
* [vue-cli git 链接](https://github.com/vuejs/vue-cli)
* 什么是 webpack? [简单了解 webpack](https://webpack.github.io/docs/what-is-webpack.html)



