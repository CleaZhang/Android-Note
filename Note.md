Android 提供了一个统一的应用程序开发方法，这意味着开发人员只需要为 Android 进行开发，这样他们的应用程序就能够运行在不同搭载 Android 的移动设备上。
环境/软件：JDK、Android SDK、JRE、Android Studio
架构：
[图片]
https://www.runoob.com/android/android-architecture.html?ivk_sa=1021577k
底层Linux，提供系统基本功能（硬件）。
程序库、安卓程序库（Java）
运行时：ART运行环境（Dalvik 虚拟机）使得每一个 Android 应用程序运行在自己独立的虚拟机进程，并拥有一个虚拟机实例。提供一系列核心的库来为 Android 应用程序开发者使用标准的 Java 语言来编写 Android 应用程序。
应用框架：以 Java 类的形式为应用程序提供服务，开发者可以在应用中使用。
应用程序：顶层应用程序，包括你写的程序。

组件：
应用程序组件：
暂时无法在飞书文档外展示此内容
暂时无法在飞书文档外展示此内容

暂时无法在飞书文档外展示此内容
android通过package name来区分，具有唯一性。
app-代码、资源文件
build-编译文件
没有在AndroidManifest.xml注册的activity是不能使用的。
自定义的活动必须继承Activity或者Activity的子类（如AppCompatActivity）才能拥有它的特性。
res/存放文件：drawable-图片，mipmap-图标，values-字符串、样式等配置，layout-布局
逻辑与视图分离

targetSdkVersion表示在该版本已经做过充分恶事，系统会启用一些新的功能和特性，如制定22说明只在android5.1上测试，6.0的新功能不会启用。
versionCode是指定项目版本号。
testInstrumentationRunner用于在当前项目中启用JUnit测试，可以编写测试用例。
Android Studio直接运行生成的都是测试版安装文件。
3种依赖方式：本地（jar或目录）、远程（域名：工程名：版本号，Gradle会在构建时检查是否有本地缓存）、库（implementation project(':projectName')。

android.util.log
Log.v()意义最小verbose
Log.d()调试信息debug
Log.i()重要数据info
Log.w()警告信息warn
Log.e()错误信息error
Logcat过滤器筛选日志，关键字过滤支持正则表达式。

Java是解释型语言，解释器实时将源码解释成二进制数据。Kotlin与Java 100%兼容，可以直接调用Java代码，使用Java的三方库，依旧编译出class文件，JVM识别。Kotlin愈发更简洁、高级，语言安全性更高。
Kotlin每一行代码不需要加；
Kotlin中定义变量只允许两种关键字：val和var。
val（value）声明不可变的变量，对应java中的final；var（variable）声明可变的变量。——类型推导机制
val a: Int =10显式地声明变量来延迟赋值，在Kotlin中类型首字母大写，抛弃了java中的基本数据类型，使用了对象数据类型，不再是关键字，有自己的方法和继承结构。
永远优先使用var来声明变量。
  函数接收的参数可以是任意多的（可以无），参数名:参数类型；函数返回类型，如果没有返回值可以不写
fun methodName(param1: Int, param2: Int): Int{
return 0
}
当函数只有一行代码时，可以不用写函数体，直接写在函数定义的尾部，用等号链接。return关键字也可以省略。
fun largerNumber(num1:Int, num2:Int)=max(num1,num2)
——Kotlin出色的类型推导机制可以判断返回值必然是Int，因此可以不用再显式地声明返回值类型。

程序的3种执行语句：
1.顺序语句
2.条件语句：if和when
if 有返回值，是if语句每个条件中最后一行代码的返回值。
val value=if(num1>num2){
num1}——此处没有重新赋值，因此可以用val
else{
num2
}
return value——————value也是多余变量，可以直接return if()，还可以进一步精简=if

when类似于java中的switch，但更强大。不受传入变量类型限制，不需要加break
匹配值->{执行逻辑}
fun getScore(name:String)=when (name){
"Tom"->86
"Jim"->77
else->0
}
fun checkNum(num:Number){
when(num){
is Int->println("is Int")——is关键字相当于instanceof，Number是个抽象类，Int等都是它的子类，因此可以使用类型匹配来判断
else->println("not support")
}}
也可以不带参数，Kotlin判断字符串或对象是否相等可以直接用==
fun getScore(name:String)=when{
name== "Tom"->86
name.startsWith("Jim")->77
else->0
}

3.循环语句：while和for
while与java类似，for-i被舍弃，for-in（即java中的for each）可以遍历区间、数组和集合，特殊场景for-in无法实现可以用while代替
val range=0..10——..是创建两端闭区间的关键字，表示[0,10]
for (i in 0..10){
println(i)
}——结果为0 1 2 3……10

val range=0 until 10——左闭右开[0,10)
for (i in 0 until 10 step 2){——每次循环递增2，即i=i+2
println(i)
}——结果为0 2 4 6 8

for (i in 10 downTo 1){——降序区间[10，1]
println(i)
}

File通常用于编写Kotlin顶层函数和扩展函数。
Kotlin中实例化类的方法与java基本类似，去掉了new关键字。
val p=Person()
p.name="Jack"——赋值

继承
Kotlin中任何一个非抽象类默认不可以被继承！
（抽象类无法创建实例，一定要由子类去继承才能创建实例）
——加上open关键字
class Student : Person(){——Student继承Person，java中关键字为extend，Kotlin中变为了冒号。子类的主构造函数调用父类的哪个构造函数，在继承时通过括号指定。()表示无参数构造函数，:Person(name,age)此时不能再将它们声明成val，会导致和父类中同名的name和age字段冲突。
}

主构造函数和次构造函数
主构造函数没有函数体，直接定义在类名后即可:
class Student(val sno:String, val grade:Int):Person(){——Student没有显式地定义主构造函数去继承时可以不加括号
init{——结构体，所有主构造函数中的逻辑都可以写在这。大多情况不需要写。
println("sno is"+sno}
}
val student=Student("a123",5)——实例化时必须传入构造函数要求的所有参数

次构造函数可以有多个，可以用于实例化一个类。通过constructor关键字来定义。
constructor(name:String,age:Int):this("",0,name,age)——this关键字调用主构造函数，并将sno和grade赋值成初始值
constructor():this("",0)——this调用刚才定义的次构造函数，并将name和age参数也赋值为初始值，由第二个次构造函数简介调用主构造函数。
有三种方式对Student进行实例化
val student1=Student()
val student2=Student("Jack",19)
val student3=STudengt("a123",5,"jack",19)
Kotlin允许直邮次构造函数、没有主构造函数，super关键字直接调用父类的构造函数。
class Student:Person{
constructor(name:String, age:Int) : super(name,age){
}}
Kotlin和Java都是单继承结构语言，只能有一个父类，但可以有多个接口（java中关键字为implements，kotlin中使用冒号中间用逗号进行分隔）。
class Student(name: String, age: Int) : Person(name,age), Study{——继承Person，实现Study接口，Study不加括号因为他没有构造函数可以去调用
override fun readBooks(){——重写父类或者实现接口中的函数
}}
可以对接口进行默认实现，即我在Study接口实现了doHomework()的逻辑时，一个类去实现Study接口时不会强制要求再实现doHomework()
面向接口编程/多态
// 1. 定义【学习】接口：规定必须实现两个方法
interface Study {
    fun readBooks()
    fun doHomework()
}

// 2. Student 学生类 实现 Study 接口
class Student(val name: String, val age: Int) : Study {
    override fun readBooks() {
        println("$name is reading.")
    }
    override fun doHomework() {
        println("$name is doing homework.")
    }
}

// 3. 主函数调用
fun main() {
    val student = Student("Jack", 19)
    doStudy(student)
}

// 4. 核心：接收【接口类型】的参数
fun doStudy(study: Study) {
    study.readBooks()
    study.doHomework()
}

---
① 什么是面向接口编程？
Study 是接口，只定义行为规范：只要是 “学习的人”，就要会读书、写作业。
doStudy(study: Study) 函数不接收 Student 学生类，而是接收 Study 接口。
只要实现了这个接口的类（学生、老师、学霸等），都能传进去调用方法。
好处：不用关心具体是谁，只关心能不能学习，代码更通用。
② 什么是多态？
同一个接口 / 父类，不同子类有不同实现，调用时自动执行子类逻辑。
表面上：study 是 Study 接口类型
实际上：传进去的是 Student 学生实例
调用 study.readBooks()，自动执行 Student 类里的实现代码，输出 Jack is reading.

---
为什么不直接 student.readBooks ()？
直接写：
fun main(){val student = Student("Jack",19)
    student.readBooks()
    student.doHomework()}
也能运行，但只能给学生用。
而用 doStudy(study: Study)：以后你新建 Teacher、Pupil 类，只要实现 Study 接口，直接丢进 doStudy() 就能用，不用修改函数代码。

Kotlin的4种函数的可见性修饰符
public：对所有类可见，默认符（Java中default才是）
private：只对当前类内部可见
protected：只对当前类和子类可见（Java中对当前类、子类和同一包路径下可见）
internal：只对同一模块中的类可见
[图片]

数据类的实现
data class Cellphone(val brand: String, val price: Double)——data关键字表面这个类是一个数据类，Kotlin会根据主构造函数中的参数自动生成equals()、hashCode（）、toString（）等方法。

单例类
Kotlin中特有的。使用object关键字，调用时类似于Java中静态方法的调用。
object Singleton{
}
Singleton.singletonTest()——实际Kotlin自动创建了一个Singleton类实例，并保证全局只会存在一个Singleton实例。

Lambda编程
集合：List，Set，Map
val list=ArrayList<String>()
list.add("Apple")
val list=listOf("Apple","Banana")——不可变的集合，只能用于读取，无法进行增删改
val list=mutableListOf("Apple","Banana")——可变的集合
for(fruit in list){println(fruit)}
setOf()
mutableSetOf()
Set集合中不开放重复的元素，如果有多个相同的元素，只会保留其中一份。
val map=HashMap<String, Int>()
map["Apple"]=1

val number=map["Apple"]

val map=mapOf("Apple" to 1, "Banana" to 2)——此处的to并不是关键字，是一个infix函数
for((fruit,number) in map){——将键值对变量一起声明到一队口号里，每次遍历的结果会赋给这两个键值对变量
println(fruit+number)
}
Lambda表达式：{参数名1: 参数类型, 参数名2:参数类型->函数体}
如果有参数传入到lambda表达式中，我们还需要声明参数列表，参数列表的结尾是用一个->符号表示参数列表的结束以及函数体的开始，函数体中可以写任意行代码，最后一行会自动作为lambda表达式的返回值。
val maxLengthFruit= list.maxBy(){fruit: String -> fruit.length}——当lambda参数是函数的最后一个参数时，可以将表达式移到函数括号外；当lambda参数是唯一一个参数的话还可以将括号省略。
类型推导机制——>大多数时候不必声明参数类型，String也可以省略
lambda表达式只有一个参数时也不需要声明参数名，可以用it关键字来代替
val maxLengthFruit= list.maxBy{it.length}
map函数是最常用的一种函数式API，用于将集合中的每个元素映射成一个另外的值，映射规则在lambda表达式中指定，最后生成一个新的集合。
val newList=list.map{it.toUpperCase()}
any函数用于判断集合中是否至少存在一个元素满足条件；
all函数用于判断集合中是否所有元素都满足条件
val anyRe=list.any{it.length<=5}
val allRe=list.all{it.length<=5}

函数式API仅适用于Java单抽象方法接口调用（即接口中只有一个待实现方法）
Kotlin舍弃了new关键字，改用object。
Thread(Runnable{
//Runnable里只有一个待实现方法，这里没有显式重写run()方法，kotlin也能自动明白Runnable后面的lambda表达式是在run()中实现的内容——省略：override fun run(){}
 println("Thread is running")
}).start()
空指针异常处理
kotlin利用编译时判空检查的机制几乎杜绝了空指针异常——将空指针异常检查提前到了编译时期，修正才能成功运行。kotlin默认所有的参数和变量都不可为空，可为空的类后面加一个问号，Int?表示可为空的整形。
?.操作符：当对象不为空是正常调用，对象为空时则什么都不做
a?.doSomething()
?:表达式：左边不为空则返回左边结果，否则返回右边
val c=a?:b
fun getTextLength(text:String?)=text?.length?:0
!!非空断言工具：在对象后面加!!强行编译通过空指针检查
let函数：非关键词or操作符，提供函数式API接口，将原始调用对象作为参数传递到lambda表达式中。
obj.let{——调用obj对象的let函数，lambda表达式代码会立刻执行，obj对象本身回作为参数传递到lambda表达式中，obj2其实就是obj，
obj2->//具体业务逻辑
}
let函数可以处理全局变量的判空问题，if无法做到（可能会被其他线程修改。能用 ?.let 处理全局可空变量，不是因为它解决了多线程可见性 / 竞争问题，而是因为它把全局 var 拷贝成局部 val，从而在 lambda 里能按 “非空” 安全使用。）。
let函数配合?.操作符
fun doStudy(study: Study?){
study?.let{stu->
stu.readBooks()
stu.doHomework()
}
}
?.操作符表示对象为空时什么都不做，不为空时调用let函数，将study对象本身作为参数传递到lambda表达式。

字符串内嵌表达式（不需要加号连接符）
"hello, ${obj.name}. nice to meet u"

给函数设定参数默认值（很大程度替代次构造函数）：调用此函数时不会强制要求调用方为此传值，没有传值的情况下自动使用参数默认值。
Kotlin提供了键值对的方式来传参，可以忽略顺序。
printParams(str="world")
在给主构造函数每个参数都设定了默认值之后，我们就可以用任何传参组合来对类进行实例化。
class Student(val sno: String="", val grade: Int=0, name: String="", age: Int=0) : Person(name, age){
}

Backwards Compatibility表示回味项目启动向下兼容旧版系统的模式。
任何activity都应该重写onCreate()方法。
注意这里file name的layout不能写大写！Android requires lowercase letters only for resource folders

在xml中定义一个id使用@+id/id_name，引用一个id使用@id/id_name
android:layout_width="match_parent"——和父元素一样宽
“wrap_content“指刚好包含里面的内容就行
通知
Toast：将一些短小的信息通知给客户，这些信息会在一段时间后自动消失不占用屏幕空间。
触发点：
val button: Button=findViewById(R.id.button)//得到按钮实例，返回一个继承自view的泛型对象，kotlin无法自动推导因而要显式地声明成Button类型。
button.setOnClickListener{
 Toast.makeText(this, "You clicked Button", Toast,LENGTH_SHORT).show() //通过静态方法makeText()创建出一个toast对象-3个参数，第一个context，activity本身就是一个context对象这里可以直接传入this；第二个toast要显示的文本内容；第三个展示toasy显示的市场，两个内置常量：Toast.LENGTH_SHORT，Toast.LENGTH_LONG
}//注册监听器
Kotlin编写的android项目在app/build.gradle文件的头部默认引入了一个kotlin-android-extensions插件，会根据布局文件中定义的控件id自动生成一个具有相同名称的变量，我们可以和在activity里直接使用这个变量。——需要导包

Kotlin的语法糖在背后自动调用set、get方法，因而可以直接对字段进行赋值和读取
val book=Book()
book.pages=500
val bookPages=book.pages

定义菜单onCreateOpetionsMenu()，还要定义菜单响应事件onOptionsItemSelected()——通过item.itemId来判断点击的是哪一个菜单项。

finish()——销毁当前activity，从内存中移除

Intent
任何activity都需要在AndroidManifest.xml中注册，不过android studio已经自动完成。
Intent：程序中各组件之间交互的一种方式，指明当前组件想要执行的动作，还可以在不同组件之间传递数据。一般可以用于启动Activity、启动Service以及发送广播等场景。
显示Intent：
button.setOnClickListener{
val intent=Intent(this, SecondActivity::calss.java)//第一个参数context提供启动activity的上下文，第二个参数class用于指定想要启动的目标activity（相当于SecondActivity.class）
startActivity(intent)//启动目标activity
}
隐式Intent：不明确指出想要启动哪个activity，指定一系列action和category等信息，交由系统分析这个Intent，并帮我们找到合适的activity去启动。通过在AndroidManifest.xml中<activity>标签下配置<intent-filter>可以指定当前activity能够响应的action和category。只有action和category同时匹配才能响应。
✅ 跨 App、系统功能：隐式 Intent 完全允许，日常大量用
❌ 自己 App 内部组件：隐式 Intent 被限制，默认不让用
<activity
    android:name=".SecondActivity"
    android:exported="false"
    android:label="@string/title_activity_second"
    android:theme="@style/Theme.ActivityTest">
    <intent-filter>
        <action android:name="com.example.activitytest.ACTION_START" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.MY_CATEGORY" />//可以有几个category声明
    </intent-filter>
</activity>
val intent=Intent(Intent.ACTION_VIEW)//安卓系统内置动作，常量值为android.intent.action.VIEW
intent.data=Uri.parse("https://www.baidu.com")//Uri.parse()方法将网址字符串解析成一个Uri对象
startActivity(intent)
<intent-filter>中还可以配置<data>标签，用于更精确地指定当前activity能够响应的数据：
android:scheme 用于指定数据的协议部分，例如https
android:host 用于指定数据的主机名部分，例如www.baidu.com
android:port 用于指定数据的端口，一般紧随在主机名之后
android:path 用于指定主机名和端口之后的部分
android:mineType 用于指定可以处理的数据类型，允许使用通配符的方式指定
只有当<data>标签中指定的内容和Intent中携带的Data完全一致时，当前activity才能响应该intent。
<activity
    android:name=".ThirdActivity"
    android:exported="true">
    <intent-filter tools:ignore="AppLinkUrlError">
        <action android:name="android.intent.action.VIEW"/>
        <category android:name="android.intent.category.DEFAULT"/>
        <data android:scheme="https"/> //指定了数据协议，能够响应网页打开的intent
    </intent-filter>
</activity>
拨打电话：
button1.setOnClickListener{
    val intent=Intent(Intent.ACTION_DIAL)//安卓系统的内置动作
    intent.data=Uri.parse("tel:10086")
    startActivity(intent)
    }
传递数据：
button1.setOnClickListener{
    val data="Hello SecondActivity"
    val intent=Intent(this, SecondActivity::class.java)
    intent.putExtra("extra_data",data)//第一个参数是键，用于以后从intent取值；第二个参数是要传递的数据
    startActivity(intent)
    }
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.second_layout)
    val extraData=intent.getStringExtra("extra_data")//传入相应的键值，有数据类型的区分getIntExtra……
    Log.d("SecondActivity","extra data is $extraData")
}
startActivityForResult()方法启动activity，期望在activity销毁的时候能够返回一个结果给上一个activity，接收两个参数，第一个还是Intent，第二个是请求码，用于在之后的回调中判断数据的来源，请求码只要是唯一值即可。
button1.setOnClickListener{

    val intent=Intent(this, SecondActivity::class.java)
    startActivityForResult(intent,1)
}
val button2: Button =findViewById(R.id.button2)
button2.setOnClickListener{
    val intent= Intent()
    intent.putExtra("data_return","Hello First")
    setResult(RESULT_OK,intent)//专门用于向上一个activity返回数据，第一个参数返回处理结果，一般用RESULR_OK或RESULT_CANCELED，第二个则把带有数据的intent传递回去
    finish()//销毁当前activity
}
由于是用startActivityForResult()方法启用SecondActivity的，在SA被销毁后会回调上一个activity的onActivityResult()方法来得到返回数据
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    when (requestCode) {
        1 -> if (resultCode == RESULT_OK) {
            val returnedData = data?.getStringExtra("data_return")
            Log.d("FirstActivity", "Return data is $returnedData")
        }
    }
}
onActivityResult()方法有3个参数，第一个requestCode即我们启动activity时传入的请求码；第二个resultCode即返回数据时传入的处理结果；第三个参数data即携带着返回数据的intent。一个activity中可能会用startActivityForResult去启动很多不同的activity，每个activity返回的数据都会回调到on这个方法，因此首先要做的就是通过检查requestCode的值来判断数据来源，再通过resultCode来判断处理结果是否成功，最后从data取出值。
如果在SA中通过Back键返回FA，可以通过重写SA的onBackPressed()方法来解决
override fun onBackPressed() {
    val intent = Intent()
    intent.putExtra("data_return", "Hello FirstActivity")
    setResult(RESULT_OK, intent)
    finish()
}
从 Android 13（API 33）+ AndroidX Activity 1.6.0+ 开始：onBackPressed () 被弃用
改用 AndroidX 的 OnBackPressedDispatcher + OnBackPressedCallback 才能同时处理：
- 物理返回键
- 系统返回手势（侧滑）
- 兼容到旧系统

安卓使用任务task来管理activity，一个任务就是一组存放在栈里的activity的集合，这个栈也被称为返回栈back stack。每当我们启动一个新的activity，他就会入栈并处于栈顶；使用back键或者finish()销毁时出栈。系统总是会显示栈顶的activity给用户。
activity的4种状态：
1.运行状态：处于栈顶时
2.暂停状态：不再处于栈顶，但依然可见（不是每个activity都会占满屏幕）
3.停止状态：不再处于栈顶，完全不可见。系统仍然会为这种actibity保存响应的状态和成员变量，但并不是完全可靠的，当其他地方需要内存时，处于停止状态的activity可能会被系统回收。
4.销毁状态：从返回栈中移除。系统倾向于回收这种activity以保证内存充足

activity的生存期：
7个回调方法
onCreate()：会在activity第一次被创建时调用，初始化操作，比如加载布局、绑定事件等
onStart()：activity由不可见变为可见时调用
onResume()：activity准备好和用户进行交互的时候调用，此时activity以定位于返回栈的栈顶并处于运行状态
onPause()：系统准备去启动或者恢复另一个activity时调用。通常会在这个方法中将一些消耗CPU的资源释放掉，以及保存一些关键数据，但是这个方法执行速度一定要快，否则影响新的栈顶activity使用
onStop()：在activity完全不可见时调用，与onPause()的主要区别在于如果启动新的activity时一个对话框式activity，那么onPause()方法会得到执行而onStop()方法不会执行
onDestroy()：这个方法在activity被销毁之前调用，之后activity的状态变为销毁状态
onRestart()：这个方法在activity由停止变为运行状态之前调用，即activity被重新启动
除了onRestart外都是两两相对，从而可以将activity分为3中生存期：
完整生存期：activity在onCreate()方法和onDestroy()方法之间所经历的就是完整生存期。
可见生存期：activity在onStart()方法和onStop()方法之间所经历的就是可见生存期。在可见生存期中，activity对用户总是可见的，即便有可能无法和用户进行交互。我们可以通过这两个方法合理地管理那些对用户可见的资源，从而保证停止状态的activity不会占用过多内存。
前台生存期：activity在onResume()方法和onPause()方法之间所经历的就是前台生存期。前台生存期内，activity总是处于运行状态，可以和用户进行交互。
[图片]

安卓系统内置有很多主题可以选择，也可以自己定制主题。@style/Theme.Appcompat.Dialog（AndroidManifest.xml）
如果用户返回的activity先前已经被回收，这种情况下还是会返回目标activity，但不会执行onRestart()方法，会执行onCreate()方法重新创建一次。
activity提供了一个onSaveInstanceState()回调方法，保证activity被回收之前一定会被调用来解决临时数据被回收的问题。onSaveInstanceState携带一个Bundle类型的参数，提供一系列方法用于保存数据，如putString()。每个保存方法需要传入两个参数，第一个是键，用于后面从Bundle取值，第二个参数是真正要保存的内容。
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    val tempData = "Something"
    outState.putString("data_key", tempData)
}
onCreate方法中的Bundle一般情况下是null，如果有保存数据则会带有之前保存的全部数据，可通过对应的取值方法将数据取出
if(savedInstanceState!=null){
    val tempData=savedInstanceState.getString("data_key")
    Log.d(tag,"tempData is $tempData")
}
可以将Bundle和Intent结合起来做存取数据，如将bundle存入intent，到目标activity中再从intent取出bundle取出数据。

4种启动模式：
可以在AndroidManifest.xml中通过<activity>标签指定android:launchMode属性来选择启动模式。
standard：默认启动模式。在standard模式下，每当启动一个新的activity，它就会在返回栈中入栈，并处于栈顶的位置。对于使用standard模式的activity，系统不会在乎这个activity是否已经在返回栈中存在，每次启动都会创建一个该activity的新实例。
singleTop：在启动activity时如果发现返回栈的栈顶已经是该activity，则认为可以直接使用它，不会再创建新的activity实例。不过档目标activity未处于栈顶时，再次启动还是会创建新的实例。（多一个检查栈顶的逻辑）
<activity android:launchMode="singleTop">
singleTask：每次启动activity时，系统首先会在返回栈中检查是否存在该activity的实例，如果发现已经存在则直接使用该实例，并把在这个activity之上的所有其他activity统统出栈；如果没有发现就会创建一个新的activity实例。（如果制定了不同的taskAffinity也会启动一个新的返回栈——任务亲和性 ( taskAffinity ) 是 Activity 的属性 ，该值是软件包的包名 不能是应用的默认包名, 定义在 AndroidManifest.xml 或 build.gradle 配置文件中，具有相同的任务亲和性 ( taskAffinity ) 属性的 Activity , 会倾向于放在同一个任务 ( 返回堆栈 ) 中。② 相同应用 , 不同的亲和性 : 如果在同一个应用中 , 为 某个 Activity 设置了不同的亲和性 , 那么打开这个 Activity 界面时 , 就会在其它的任务中打开该界面 ;
③ 不同应用 , 相同的亲和性 : 如果其它应用 Activity 界面的亲和性 属性就是本应用的包名 , 那么打开该 Activity 界面时 , 该界面就会放入本应用的 返回堆栈中 ; ）
singleInstance：指定为singleInstance模式的activity会启用一个新的返回栈来管理这个activity，不管哪个程序访问这个activity都会同用一个返回栈，解决了共享activity实例的问题。
[图片]
activity.isFinishing判断activity是否正在销毁中
杀掉当前进程：android.os.Process.killProcess(android.os.Process.myPid())
——通过myPid()方法来获取当前程序的进程id，killProcess方法只能杀掉当前的程序进程，不能杀掉其他程序

companion object中的方法都可以使用类似Java静态方法的形式调用。

标准函数
with：给一个对象批量调用方法 / 设置属性，不用重复写对象名字。两个参数，第一个参数可以时任意类型的对象，第二个参数是lambda表达式。lambda表达式里提供第一个参数对象的上下文，并使用lambda表达式中的最后一行代码作为返回值返回。
val result=with(obj){
 //obj的上下文
"value"//with函数的返回值
}

run：通常不会直接调用，而是要在某个对象的基础上调用。run函数只接受一个lambda参数，并且会在lambda表达式中提供调用对象的上下文，使用最后一行代码作为返回值。
val result=obj.run{
 //obj的上下文
"value"//run函数的返回值
}

apply：都要在某个对象上调用，并且只接受一个lambda参数，也会在lambda表达式中提供调用对象的上下文，但是apply函数无法指定返回值，而是自动返回调用对象本身。
val result=obj.apply{
 //obj的上下文
}//result==obj

