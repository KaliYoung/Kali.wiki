1：kali安装后需要添加更新源，鉴于kali提供的官方更新源与国内链接的问题，需要自己添加更新源！
root权限下:
调出终端，在终端下输入  
vim /etc/apt/sources.list  #命令输出的意思就是，用vim编辑器打开sources.list并进行编写#在官方源的下方填写下列地址！    
deb http://http.kali.org/kali kali main non-free contrib
deb-src http://http.kali.org/kali kali main non-free contrib
deb http://security.kali.org/kali-security kali/updates main contrib non-free
deb http://ftp.sjtu.edu.cn/debian wheezy main non-free contrib
deb-src http://ftp.sjtu.edu.cn/debian wheezy main non-free contrib
deb http://ftp.sjtu.edu.cn/debian wheezy-proposed-updates main non-free contrib
deb-src http://ftp.sjtu.edu.cn/debian wheezy-proposed-updates main non-free contrib
deb http://ftp.sjtu.edu.cn/debian-security wheezy/updates main non-free contrib
deb-src http://ftp.sjtu.edu.cn/debian-security wheezy/updates main non-free contrib
deb http://mirrors.163.com/debian wheezy main non-free contrib
deb-src http://mirrors.163.com/debian wheezy main non-free contrib
deb http://mirrors.163.com/debian wheezy-proposed-updates main non-free contrib
deb-src http://mirrors.163.com/debian wheezy-proposed-updates main non-free contrib
deb-src http://mirrors.163.com/debian-security wheezy/updates main non-free contrib
deb http://mirrors.163.com/debian-security wheezy/updates main non-free contrib
所用到的vim命令有：
a #在光标后插入文本# ，然后用上下左右键进行移动，将光标移动到官方更新源的下方，复制上面的更新源地址粘帖到vim上面，按esc输入：wq #保存并退出#
保存之后运行：
apt-get update               #刷新系统#   先输入第一个命令，目的就是把你刚才添加进去的更新源，与系统文件进行同步.
apt-get dist-upgrade         #安装更新#   第二个命令目的就是开始安装，更新软件包.
2：kali-linux 中文输入法：
apt-get install fcitx-table-wbpy ttf-wqy-microhei ttf-wqy-zenhei    #拼音五笔#
apt-get install ibus ibus-pinyin                                    #经典的ibus#
apt-get install fcitx fcitx-googlepinyin                            #fcitx拼音(建议用这个，本人用就是它)#
3：kali-linux 安装 flash player:
apt-get install flashplugin-nonfree
update-flashplugin-nonfree --install    #可以愉快的听音乐，看视频了#
4：安装一些工具(自己选择)
apt-get install terminator                   #安装多窗口终端#   (这个工具不错非常实用)
apt-get install smplayer                     #安装smplayer视频播放器#
apt-get install clementine                   #clementine音乐播放器#
apt-get install file-roller                  #安装解压缩软件#
至于浏览器用kali自带的浏览器就可以了，QQ的问题不建议装，kali毕竟是一款专业的渗透测试软件(您想在专业的黑客软件上装一个QQ聊天工具吗？少年您是在逗我玩吗？)


