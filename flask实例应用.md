4、flask实例应用
flask实例应用部分主要分为以下内容：数据库技术，模板渲染，表单，flask集成扩展。
4.1、数据库技术
数据库，一个存放数据的仓库，按照一定的数据结构来存储的。用户可以对文件中的数据运行新增、截取、更新、删除等操作。
SQL，结构化查询语言(Structured Query Language)，是一种特殊目的的编程语言，是一种数据库查询和程序设计语言，用于存取数据以及查询、更新和管理关系数据库系统同时也是数据库脚本文件的扩展名。
数据库概念模型实际上是现实世界到机器世界的一个中间层次。数据库概念模型用于信息世界的建模，是现实世界到信息世界的第一层抽象，是数据库设计人员进行数据库设计的有力工具，也是数据库设计人员和用户之间进行交流的语言。
在关系模型中，数据的逻辑结构是一张二维表。
在数据库中，满足下列条件的二维表称为关系模型：
（1）每一列中的分量是类型相同的数据；
（2）列的顺序可以是任意的；
（3）行的顺序可以是任意的；
（4）表中的分量是不可再分割的最小数据项，即表中不允许有子表；
（5）表中的任意两行不能完全相同。
关系数据库采用关系模型作为数据的组织方式。关系型数据库中，所有的数据都存储在表中，这些表用来给应用程序的实体建模。比如，一个订单管理系统中可能会包含customers, products和orders表。 一个表有固定数目的列和可变数目的行，列定义了表格对应的建模实体的属性。比如一个customers表会有name, address, phone等列。行定义了一个真实的数据条目，其中包含了所有列中的属性的值。
4.1.1、数据库概念
数据库抽象层，又被称作object-relational mappers (ORMs) 或 object-document mappers (ODMs)，提供了从高级对象到低级数据库实体的直接转换，使用起来当然会更加方便。本节以Flask-SQLAlchemy作为数据库工具，它是一个基于SQLAlchemy的Flask扩展，数据库使用SQLite数据库。
SQLite，是一款轻型的数据库，是遵守ACID的关系型数据库管理系统。整个数据库(定义、表、索引和数据本身)都在宿主主机上存储在一个单一的文件中。
SQLAlchemy 是一个强大的关系型数据库框架，它提供了高层的ORM 和 底层的原生数据库的操作，并且它能够支持多种数据库。Flask-SQLAlchemy是一个简化了SQLAlchemy操作的Flask扩展。 可以通过pip进行安装Flask-SQLAlchemy：pip install flask-sqlalchemy。
数据库URL被在配置在Flask的config对象的 SQLALCHEMY_DATABASE_URI 中，还有另一个重要的属性被配置在 SQLALCHEMY_COMMIT_ON_TEARDOWN 中用来在每次请求结束时候自动提交数据库改动，Flask-SQLAlchemy官方文档提供了更多配置选项。如图4-1是一个配置SQLite数据库的例子：


图4-1

在ORM的环境下，一个model是一个典型的Python类的对象，它包含了一些跟数据库表的列对应的属性。Flask-SQLAlchemy数据库的实例提供了一个model的基类和一系列的工具方法方法来定义他们的结构，在前面示例中的roles和users表格可以定义成如图4-2的Role和User models:


图4-2

图4-3
图4-3中，类变量 __tablename__ 定义了表名，db.Column构造函数的第一个参数是模型属性跟数据库列对应的类型。

4.1.2、数据库实操
数据库操作包括curd，即增加，更新，读取，删除等。本节将演示在Python Shell中的操作。
（1）建数据表
使用图4-4中db.create_all()来创建数据库表，它基于models类实例来进行表的构建。

图4-4
应用所在目录会发现多了一个data.sqlite的文件，这是我们在配置中指定的sqlite的数据库的名字，如果表已经存在了的话db.create_all()方法不会重新创建或者更新数据库表结构。这样对于想更改表结构可能不太方便，你可以采用删除表格让后重新创建的方式。
（2）新增数据

插入users和roles的一些数据行，models的构造函数接收属性值作为参数，注意虽然role属性被使用了，但它不是真正的数据库列，它只是一个高层次的one-to-many的relationship的展示。这些role的id都还没有被设置：因为它们是由Flask-SQLAlchemy来维护的，到目前为止它们只是一些Python对象。





图4-5
数据库图4-5中改动都被记录到了数据库提供的session中，这里你可以通过Flask-SQLAlchemy的db.session获取到它，为了把对象写到数据库它们必须先保存到session中。
db.session.commit()，把所有的数据库改动提交，这时可以检查id属性值。
数据库session对于保证数据的一致性非常重要，commit操作会把所有保存到session中的对象一次提交（原子性），如果发生了错误所有session中的对象提交都会被取消。如果你总是把相关改动放在一个session中一次性提交，这样就能避免因为只有部分改动提交成功导致的数据库不一致性。
数据库也能回滚操作，如果db.session.rollback()被调用，所有数据库session中的对象都会恢复到数据库中的状态。

（3）更新数据
数据库session中的add()方法同样也能被用于更新models，如图4-6的例子把role从“Admin”重命名为“jack”

图4-6

（4）读取数据
图4-7中，model的查询操作是返回整个表格的数据

图4-7
query对象调用形如图4-8中filter_by()的方法后会返回一个新的query，你可以按照序列方式构建多个filters。

图4-8

（5）删除数据
可以使用图4-9中session中的delete()方法来删除数据，更其他操作一样，删除也要通过session.commit()才能生效。删除mod_role后，再查询只有admin_role。

图4-9

4.2、模板渲染
模板起到了将处理业务逻辑（比如操作数据库）和 返回响应内容两者分开管理的作用。
渲染模板，可以使用该render_template() 方法。所要做的就是提供模板的名称以及要作为关键字参数传递给模板引擎的变量。Flask默认使用模板引擎Jinjia2，并在项目的templates文件夹中查找模板。要使用Jinjia2模板，第一步是定义模板，Jinjia2默然会到项目的子目录templates中寻找模板，所以在该目录下定义图4-10两个模板文件index.html和username.html。

图4-10
图4-11中模板只是一些包含文本的字符串，设置的变量标记位最终会被模板引擎用数据渲染。

图4-11


图4-12所示，启动server以后可以分别访问相对路径/index和/user/<name>索引来查看页面内容结果如图4-13和图4-14。

图4-12

图4-13

图4-14
4.2.2、定制错误页面
第三章中介绍过，Flask 有一个方便的 abort() 函数，它可以通过一个 HTTP 出错代码 退出一个请求。同时Flask可以定制特定的错误页面。
以下出错代码是用户常见的，即使应用正常也会出现这些出错代码：
（1）404 Not Found
这是一个古老的“朋友，你使用了一个错误的 URL ”信息。一个好的做法是确保 404 页面上有一些真正有用的东西，至少要有一个返 回首页的链接。
（2）403 Forbidden
如果你的网站上有某种权限控制，那么当用户访问未获授权内容时应当发送 403 代码。因此请确保当用户尝试访问未获授权内容时得到正确的反馈。
（3）500 Internal Server Error
这个代码通常表示程序出错或服务器过载。定制错误页面不至于反馈空白页面或把代码错误信息打印到屏幕上。

图4-15
图4-15中，一个出错处理器是一个返回响应的函数，就像一个视图函数类似。不同之处在于出错 处理器在某类错误引发时作出响应，而视图在发生 URL 匹配的请求时作出响应。 出错处理器传递错误错误实例，大多数情况是一个 HTTPException 。但是处理 “ 500 Internal Server Error ”的处理器除了 500 错误外还会传递未捕获的异常，例如图4-16，图4-17就是404状态码的页面。

图4-16

图4-17
出错处理器使用 errorhandler() 装饰器或者 register_error_handler() 方法注册。 出错处理器可以为一个状态码（如 404 ）注册，也可以为一个异常类注册。

响应的代码不会被设置为处理器的代码。因此请确保在从处理器返回响应时，提供恰 当的 HTTP 状态代码。
如图4-18，模拟应用报错，图4-19是对应报错页面，最后页面会展示如图4-20。


图4-18

图4-19

图4-20
“500 Internal Server Error” 的出错处理器在调试模式下不会启用，而会显示交互 调试器。


4.3、表单
本章节介绍和用户交互的表单，通过前面章节的知识，我们知道来自客户端的信息都被存储在了request这个对象中，通过 request.form来获得POST请求所提交的表单数据。在处理表单的时候，有一些工作是繁琐并且有重复性的，两个比较好的例子是：表单代码的构建、表单数据的验证。 Flask-WTF是一个基于WTForms（和表单相关的并且独立于框架的Python包）的Wrapper，它能让我们处理这些任务更加容易。你可以使用pip来安装它：pip install flask-wtf。
当使用Flask-WTF的时候，每个Web表单都属于继承自Form的类，类里面定义了一些列的属性，每个属性又有一个或者多个的校验器。

图4-21
表单的每个属性都属于类的属性，他们都是跟属性类型相关联的对象，在上述图4-21这个例子中，SimpleForm有一个叫做name的文本框，和一个叫submit的提交按钮。StringField类用于表示一个type="text"的<input>节点，SubmitField类用于表示一个type="submit"的<input>节点，它们的构造函数的第一个值是在HTML渲染中会被用作label的文本内容。StringField中包含的可选的校验器 Required()用于确保被提交数据不为空，以及校验器Length()限制输入字符数必须在4个和25个之间。

使用Flask- Bootstrap扩展flask应用，路由index()方法，在这个视图方法中，不仅包含定义表单对象还要能接收来自表单的数据。当请求参数没有指定方法类型时候会被当做GET请求。而给表单提交增加POST方法是一种常规的做法，因为POST方法有请求体，而GET方法只能把参数追加到在地址栏上。 上例中视图方法构建了一个NameForm类的示例，用于显示前面展示的表单，validate_on_submit()方法只当有表单提交并且所有校验通过时候返回True，返回值决定了如图4-22的视图方法的流程。


图4-22

bootstrap导入并应用到表单中，如图4-23，bootstrap/wtf.html定义了工具方法可以使用bootstrap的预定义样式来渲染Flask-WTF表单，wtf.quick_form()把表单的对象form实例作为参数。

图4-23
内容区域分为两个部分，第一部分是显示问候语的header部分，这里有name的条件判定，会根据name是否存在而显示不同的问候语；第二部分则使用wtf.quick_form()方法来渲染form实例。


当用户第一次访问到这个页面的时候，服务器接收到一个GET方法请求，validate_on_submit() 返回False，if分支内的内容会跳过，最终页面图4-24中显示初始状态



图4-24
当用户点击submit按钮，通过POST方法来提交请求时，validate_on_submit()调用Required()来验证name属性，如果验证不通过，则会弹出图4-25的提示框（“请填写此字段”）。

图4-25
Required()验证通过，继续验证Length()限制输入字符数必须在4个和25个之间，少于4个字符或多于25个字符（例如图4-26，图4-27），都会在输入框下出现一行提示Field must be between 4 and 25 characters long。


图4-26


图4-27
如都验证通过，if form.validate_on_submit()内的逻辑会被执行，而模板内容最后会被渲染到如图4-28的页面上。


图4-28
当你输入name点击提交，然后再刷新浏览器你会收到表单重复提交的确认提示，如图4-29。因为浏览器刷新的时候会重复一次最后发的请求，如果这个请求是POST类型，就会导致重复提交表单，当然多数时候这不是我们想要的结果。因为多数用户跟本不知道这个确认提示表示什么含义，所以最好的做法是永远不要把POST请求当做浏览器发送的最后一个请求。
为了达成这个目的，我们可以使用redirect来替代直接的POST请求，一个redirect只是一种特殊类型的response，它包含要定位到的URL，这个URL决定了最终显示的内容。当浏览器收到redirect类型的response，它会从这个URL上去用GET方式请求内容。尽管这个过程会稍微多花一点点时间 ，但是用户根本觉察不到这个过程。这么做了以后，我们的最后一个请求就是GET类型了，刷新页面也不会导致表单重复提交的问题。这个策略叫做： Post/Redirect/Get Pattern。
这种策略随之而来的一个问题是，当接收POST请求的时候，我么可以从form.data.name中获取数据，请求结束后数据就丢失了。因为我们返回了redirect类型的response需要考虑到redirect后的请求如何获取POST所提交的数据，因此应用程序需要读取name并且存储起来给redirect后的请求用。
应用程序能够通过user session来存储数据，user session是跟request context相关联的，session的使用就像标准的字典类型那样。


图4-29
如下是经过修改后实现了redirect和user session的index()版本，如图4-30。


图4-30



4.4、flask集成扩展
Flask有大量的可用于不同目的的扩展可以使用，如果这些不能满足需求，你还能找任何可用的Python包。
4.4.1、flask-script扩展
为了演示如何在应用程序中集成扩展，如下的部分会为hello.py添加一个扩展，使应用程序能携带命令行参数。
第一步：
安装Flask-Script扩展pip install flask-script，安装后模块列表中有如图4-31的扩展。

图4-31
第二步：
所有的扩展都在flask.ext模块下，我们要导入的Flask-Script是从flask.ext.script模块导入，导入后名为Manager的class可以被使用。几乎所有拓展的初始化形式都是类似的：通过把Flask实例传递给模块的构造函数。当如图4-32中manager.run执行的时候，命令行扩展的逻辑已经被注入了。

图4-32

第三步：
命令行执行，python hello.py

图4-33
如上图4-33，必选参数为runserver和shell, 这里我们要做的是启动Server。要查看runserver有哪些参数，可以如下图4-34方式：python hello.py runserver --help

图4-34
python hello.py runserver --host 127.0.0.1 --port 8080。
浏览器输入地址，会显示如图4-35页面。

图4-35

4.4.2、flask-bootstrap扩展
要使用Bootstrap，要在每个模板中引入它的JavaScript和CSS，我们可以通过使用Flask-Bootstrap来简化这个过程。安装Flask-Bootstrap后，我们只需要在自己模板中继承bootstrap/base.html，它包含了BootStrap的JavaScript和CSS的模板并且定义了很多类型的block，我们可以在子类中复写它们。
第一步，安装flask-bootstrap。pip install flask-bootstrap安装扩展，安装成功后可以看到如下图4-36所示的安装信息：

图4-36
第二步，如图4-37，导入flask-bootstrap

图4-37
第三步，制定渲染模板
模板继承上文定制错误页面的构建变得更简单了，404.html和500.html页面会有一些共有的头部，如图4-38，那么把这些共有部分放在templates/base.html，并且继承自bootstrap/base.html。base.html一个名为page_content的block，子模板只需要在这个block中复写内容。

图4-38

4.5、总结
flask作为web框架，具备web技术的所有范畴要求，并且充分实现可扩展，方便各行业应用的多元化需求，本章讲述flask实例应用部分主要分为以下内容：数据库技术，模板渲染，表单，flask集成扩展。重点阐述了这些知识，以帮助读者可以触类旁通。