闲暇时间写点东西！
今天写一写 静态库的创建和使用吧（简单说一下）！
我们实际开发中总是会看到一些.a或者.framework的文件，我们只需要把这些文件导入工程（只有.h没有.m文件），就能用里面的方法，来说说创建的过程！
库！是一些没有main函数的程序代码集合，有动态库和静态库之分，动态库，不能编译到我们的执行代码中，应用程序必须在有链接库文件的环境下运行。静态库是可以编译到我们执行代码中的，应用程序可以再没有静态库的环境中执行。
创建静态库！
1.工程->新建prodect，选择 Static Library 起个名字（名字自己喜欢能具体体现出是什么作用就好）
2.就跟平时我们创建工程一样，写方法和属性。
3.编辑程序 就ok。
4.看一看编辑前后变化
这里我们有两个细节需要注意的，①表明现在是选择的是名为pythonhater的真机Device；②libTimeDate.a文件是红色状态，表明这还不是一个实际存在的文件，我们不能在物理磁盘中找到它。只有在编译以后它才是一个实实在在的文件。
这时我们编译项目（Command+B）

这时候libTimeDate.a文件变为黑色状态了，表明编译过后它是一个真是存在于物理磁盘的文件，我们右键选择Show in Finder，出现了它的物理位置，


libTimeDate.a文件隐藏的很深，我们只要知道它存在就好。现在有个问题，我选择的是pythonhater真机Device进行 编译的，所以这个libTimeDate.a只能针对iOS真机Device进行使用，而不能在模拟器Simulator上面使用，为了解决这个问题，只 要选择模拟器Simulator进行编译，就可以生成对应的模拟器运行需要的libTimeDate.a文件。

上面的Debug-iPhones里面包含iPhone真机所需要的libTimeDate.a静态库文件，而下面的Debug-iPhoneSimulator里面包含的时iPhone模拟器所需要的libTimeDate.a静态库文件。
合并静态库
针对真机和模拟器的静态库文件只能在一个平台下面使用，好在我们可以将真机和模拟器上面的静态库文件合并成一个在真机和模拟器都可以使用的静态库文件，通过在终端输入命令即可完成该目的，

完整的命令就是：
lipo -create /Users/mini3/Library/Developer/Xcode/DerivedData/TimeDate-cthodjhjpplctjhfdbhmdcuhwnva/Build/Products/Debug-iphoneos/libTimeDate.a /Users/mini3/Library/Developer/Xcode/DerivedData/TimeDate-cthodjhjpplctjhfdbhmdcuhwnva/Build/Products/Debug-iphonesimulator/libTimeDate.a -output /Users/mini3/Desktop/libTimeDate.a
不过这个是相对自己的路径，读者可以直接将文件拖到终端即可识别完整的路径，

最后在补充上- output /Users/用户名/Desktop/libTimeDate.a,这样就在桌面生成了一个合并过后的libTimeDate.a静态库文件，它可以再真机和模拟器上面同时使用。
