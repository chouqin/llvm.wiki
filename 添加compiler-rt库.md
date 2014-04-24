首先是编译compiler-rt，竟然又要我升级cmake到2.8.8,真的有必要吗？而且升级的过程中还遇到了一个问题，就是`apt-get remove cmake*`
不起作用，不知道是不是zsh的原因。

编译好之后安装，怎么好像没什么效果，使用clang或者是gcc的时候还需要手动添加lib。

手动添加lib来进行编译`gcc smul.s -L/usr/local/lib/linux -lclang_rt.x86_64`。