500lines

* [x] [A Continuous Integration System](http://aosabook.org/en/500L/a-continuous-integration-system.html)
* [x] [contingent a fully dynamic build system](http://aosabook.org/en/500L/contingent-a-fully-dynamic-build-system.html)
   * 直接利用切面编程来动态捕捉到依赖关系，这一点这种编程技巧需要好好学习。
  
AOSA
* [x] http://aosabook.org/en/git.html
   * 所有实现都是文件实现的，内部分object db 也都是基于文件的。
   * 并且每次操作，都需要重新计算的DAG，当然存储了不少中间变量
   * 完全可以用一个特定文件目录结构进行你的数据库定义