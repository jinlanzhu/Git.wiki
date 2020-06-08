### 上传项目
##### 步骤

1. 找到项目路径  

   方法一  
   直接右键，找到Git bash，然后cd到自己的项目路径下    
   方法二    
     直接找到项目然后右键Git bash here

2. git init   

   通过git init 命令将这个项目变成一个Git可以管理的仓库  

3. git add  
   
   用git add命令，将项目下的文件添加到仓库  

4. git commit   
 
   用git commit命令把文件提交到仓库
   
   * -m后面输入的是本次提交的说明，可以输入任意内容
   * git commit命令执行成功后会告诉你，1 file changed：1个文件被改动（我们新添加的readme.txt文件）；1 insertions：插入了1行内容（test.txt有两行内容）。

5. 关联GitHub  
  
   输入git remote add origin 自己仓库地址将本地仓库关联到GitHub上，然后输入git push -u origin master将代码上传到GitHub上。  \
* 注意  
  1. 执行完后，如果没有异常，会等待几秒，然后跳出一个让你输入Username和Password 的窗口，你只要输人github的登录账号和密码就行了，好了上你的GitHub上看看项目有没有传上去吧。  
  2. 若出现问题:$ git push -u origin master  
      fatal: unable to access 'https://github.com/jinlanzhu/Blog2.git/': 
      OpenSSL SSL_read: SSL_ERROR_SYSCALL, errno 10054  
      解决方案，输入：git config --global http.sslVerify "false"，再输入：git push -u origin master 即可。 
 
### 更新项目
当以后需要更新项目的时候有四步需要走
第一步：执行git pull命令将GitHub上的代码当下来合并代码，防止提交新代码的时候起冲突
第二步：执行git add命令将代码添加到仓库
第三步：执行git commit命令将代码提交到仓库
第四步：执行git push命令将代码提交到GitHub





  

