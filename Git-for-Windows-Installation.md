## Git for Windows Installation

1. Download installer from <a href="https://gitforwindows.org"><tt>gitforwindows.org</tt></a>

1. Execec Installer. Click <tt>Next</tt>.

    ![git_install_01](images/git_install_01.png)

1. Click <tt>Next</tt>.

    ![git_install_02](images/git_install_02.png)

1. Select more components, If you want. Click <tt>Next</tt>.

    ![git_install_03](images/git_install_03.png)

1. Click <tt>Next</tt>.

    ![git_install_04](images/git_install_04.png)

1. Select your <tt>preferred text editor</tt>. Click <tt>Next</tt>.

    ![git_install_05](images/git_install_05.png)

1. Select [ <tt>Let Git decide</tt> ]. Click <tt>Next</tt>.

    ![git_install_06](images/git_install_06.png)

1. Select [ <tt>Git from the command line and also from 3rd-party software</tt> ]. Click <tt>Next</tt>.

    ![git_install_07](images/git_install_07.png)

1. Select [ <tt>Use bundled OpenSSH</tt> ]. Click <tt>Next</tt>.

    ![git_install_08](images/git_install_08.png)

1. Select [ <tt>Use the OpenSSL library</tt> ]. Click <tt>Next</tt>.

    ![git_install_09](images/git_install_09.png)

1. Select [ <tt>Checkout as-is, commit as-is</tt> ]. Click <tt>Next</tt>.

    ![git_install_10](images/git_install_10.png)

1. Select the one you prefer. Click <tt>Next</tt>.

    ![git_install_11](images/git_install_11.png)

1. Select [ <tt>Default(fast-forward or merge)</tt> ]. Click <tt>Next</tt>.

    ![git_install_12](images/git_install_12.png)

1. Select [ <tt>Git Credential Manager</tt> ]. Click <tt>Next</tt>.

    ![git_install_13](images/git_install_13.png)

1. Select <tt>Both</tt>. Click <tt>Next</tt>.

    ![git_install_14](images/git_install_14.png)

1. Click <tt>Install</tt>.

    ![git_install_15](images/git_install_15.png)

1. Click <tt>Finish</tt>.

    ![git_install_16](images/git_install_16.png)

1. Open 


C:\Users\kan>git config --global [user.name](http://user.name/) "JianWu_win10"

C:\Users\kan>git config --global [user.email](http://user.email/) "[JianWu013@ybb.ne.jp](mailto:JianWu013@ybb.ne.jp)"

C:\Users\kan>git config --list
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
http.sslbackend=openssl
http.sslcainfo=C:/Program Files/Git/mingw64/etc/ssl/certs/ca-bundle.crt
core.autocrlf=false
core.fscache=true
core.symlinks=true
core.editor=notepad
pull.rebase=false
credential.helper=manager
credential.https://dev.azure.com.usehttppath=true
init.defaultbranch=master
user.name=JianWu_win10
[user.email=JianWu013@ybb.ne.jp](http://user.email%3DJianWu013@ybb.ne.jp/)
credential.helper=manager
