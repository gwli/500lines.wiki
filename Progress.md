500lines

*  [x] [A Continuous Integration System](http://aosabook.org/en/500L/a-continuous-integration-system.html)
*  [x] [contingent a fully dynamic build system](http://aosabook.org/en/500L/contingent-a-fully-dynamic-build-system.html)
   * 直接利用切面编程来动态捕捉到依赖关系，这一点这种编程技巧需要好好学习。
* [x] [clustering-by-conensus](http://aosabook.org/en/500L/clustering-by-consensus.html)
   * 实现一个最简单的分布式网络共识的协议算法，这些是区域链中一个基本过程。
   * 难点是如何解决死锁以及收敛速度的问题
* [x] [a simple web server](http://aosabook.org/en/500L/a-simple-web-server.html)
   * 直接利用 python http server 类实现了，基于socket 来处理http 的基本的原语。
   * 简单实现了list directory 与 CGI 的实现原理。
    ```
       def run_cgi(self, full_path):
        cmd = "python " + full_path
        child_stdin, child_stdout = os.popen2(cmd)
        child_stdin.close()
        data = child_stdout.read()
        child_stdout.close()
        self.send_content(data)
    ```
* [x] [a web crawler with asyncio-coroutines](http://aosabook.org/en/500L/a-web-crawler-with-asyncio-coroutines.html)
   * 并且通过python的创始人讲解coroutines的实现原理，同于python call 并且解释器在堆上的实现，并没且采用操作的栈空间，callframe记录了直last指令，可以拼复现场，实现中断执行。 
   * 并且比较好IO密集型与CPU密集型，采用方式不一样的。
   * 对于对于不同问题，可以采用不同编程模型，但是一定要注意语言本身计算模型是否适合。
   * 内管理模型，以及函数callstack的实现模型可以更多的实现划模型。例如GPU的计算模型就不一样。指令集对应不同计算模型。
* [x] [a python interpreter written in python](http://aosabook.org/en/500L/a-python-interpreter-written-in-python.html)
   * 短短不到500行就把把一个stack_based 虚拟机的执行部分就给讲明白了。
   * 明白了callstack的实现的原理以及function call实现的原理。同时也应该明白，这指示一个简单的起点，你是可以利用修改frame操作实现一些复杂的计算模型。
   * 同时这也出一个hack解释器的办法，只需要修改你需要的，把不需要修改的还扔给CPython来执行。
   * 同时也学会了 dis.dis模块的使用。
   * 同时你利用系统的堆与栈的管理模型，实现出来一个不一样的功能堆与栈，并且是自己管理的，这样增加了多overhead这是变化的，并且可以根据你应用要求性能决定如何减少这个overhead. 当然可以出一个JIT的编译器，把这个overhead给降下去。


* [x] [static-analysis](http://aosabook.org/en/500L/static-analysis.html)
   * 充分利用编译器的内部的AST进一步进行分析，这个也正是VS的intellisense 与intellcode的实现原理之一。
   * 通过一个简单的类型变量解析了编程语言julia自身的动态模型。
   * 讲解如何解决拼写错误的最简单方法
   * 最简单类型低套的方法。
   * 一个编程最基本的module模块单位是CPU的指令集，然asm code block. 再往上是是函数，类，module,以及package. 

* [x] [a simple object model](http://aosabook.org/en/500L/a-simple-object-model.html)
   * 同时一个语言来实现另一门语言，但是采用相同语法，可以必须写新的语法饰解析。
   * 提供了两类实现机制 Method-Based Model,以及Attribute-Based Model. 其核心：
      * 链表
      * 调用的查找机制
   * Meta-Object Protocols 机制的实现， 就像python里大量的__setattr__ 函数一样。 每一个相当于协议的接口。
     ```python
     class Class(Base):
    ...

    def method_resolution_order(self):
        """ compute the method resolution order of the class """
        if self.base_class is None:
            return [self]
        else:
            return [self] + self.base_class.method_resolution_order()

    def issubclass(self, cls):
        """ is self a subclass of cls? """
        return cls in self.method_resolution_order()
     ```
* [x] [an event driven web framework](http://aosabook.org/en/500L/an-event-driven-web-framework.html)

    * 用racket 语言实现一个event-driven server, write a web-based game prototyping tool. 
    * 这个对于游戏网络游戏特别有用，这个需要多大量的交互，并且还有广播，以及协同的机制。
    * 对于是对于未来的web steam gaming 是一个巨大的方向。
    * 最简单分界，那就是simulate与rendering分界。 
    * 或者就是传图片，这个带宽就很高要求了。
* [x] [blockcode-a-visual-programming-toolkit](http://aosabook.org/en/500L/blockcode-a-visual-programming-toolkit.html)
    * 用javascript 来实现一个可视化编程介面。


* [x] [an-archaeology-inspired-database](http://aosabook.org/en/500L/an-archaeology-inspired-database.html)
    * 360行实现了，no-sql的内存数据库。
    * 其实更加知道的内存数据库应该是tensor. 





















AOSA
* [x] [continus Integration](http://aosabook.org/en/integration.html)
   * 总结当下两种 master/slave,分布式 各自的优缺点
   * 未来发展能统一build/test protocol.
   * 真正CI能够多个任务协作，而是一个任务简单 build/test/packaging.
   * 难点是真正适合各个产品与DevOp的模式定制 

* [x] http://aosabook.org/en/git.html
   * 所有实现都是文件实现的，内部分object db 也都是基于文件的。
   * 并且每次操作，都需要重新计算的DAG，当然存储了不少中间变量
   * 完全可以用一个特定文件目录结构进行你的数据库
* [x] [firfox release process](http://aosabook.org/en/ffreleng.html)
   * firfox release流程机制，尽可能减少手工，就会减少出错的机会。
      * auto tag all repo
      * autosign 签名来防篡改
      * auto locale repack
   * 由于功能越多，用户越多，系统出错之后的影响也就越大，尤其是安全漏洞。更是要求发布补丁。
   * 增量的安装更新，
   * 更量的部分更新
   * 以及不down机的更新。
   * 流程机制灵活性，需要可以中断，并且能够从断点开始。而不是每一次都零开始。在有cache,并且还要保证cache的一致性。这个是难点
   * 优化从度量开始，最简单的流程度量，那就是邮件时间戳。
   * 在系统更新中，一个要注意时间同步的问题，并且要注意时区的问题。
 * [x] [Python packaging](http://aosabook.org/en/packaging.html)
   * 统一规范的meta接口，这个系统能够容，例如让apt and pip 安装包能够相互的认识等。
   * 向前兼容就是一个大坑，所以在没有稳定之前就大面积的推广，就是会死的很惨。
     * 新加不改以及这个规则很重要。
     * package,package2,package3就是这么来的
   * 版本号的计算规则也很重要。 建立完备的 >,=,< 关系