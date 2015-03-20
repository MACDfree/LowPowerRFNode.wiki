1. 头文件包含问题

    由于C文件和H文件在不同文件夹下，使用IAR编译工程会无法找到H文件。解决方法为：1.在IAR中选中工程文件，右击后点击**Options**；2.在弹出对话框中左侧点击**C/C++ Compiler**选项，然后在右侧标签页中选择**Preprocessor**标签页；3.在第一个文本框（Additional include directories）中添加一行`$PROJ_DIR$/lib`；4.在工程根目录中新建文件夹**lib**，将H文件移动到此文件夹中。