# backleak

赛事：蓝桥杯 2024 网络安全赛道 全国总决赛
类型：Web / 源码泄露
题目描述：小蓝在服务器上直接编辑文件时，不小心意外退出环境

原理：Vim交换文件泄露源码

## 步骤如下:
1.看题目提示

首页只有一句：“你知道^M是什么吗？”
有相关知识得：^M=CR(回车符),题目中说"小蓝在服务器上直接编辑文件时，不小心意外退出环境"，推测有文件泄露相关信息

2.扫描

由dirsearch扫描得：→200 /.index.php.swp
看来里面有swp文件，尝试下载

3.读取
读取swp文件后发现有题目相关源码：
<?php
if (@$_POST['flag'] == 'ok') {
    $flag_content = file_get_contents('/flag');
    echo $flag_content;
} else {
    echo "Invalid request";
}
?>
为php源码

4.尝试夺取flag
由上述源码知，php源码中需要构造 post 请求，且请求体需要输入 flag=ok
方法一：
用Burp Suit抓包之后更改请求方式由GET变为POST，夺得flag(注：flag 逻辑在 vi.php 里，不在 index.php 里，所以请求行的路径也需要改：
index.php改为vi.php)
方法二：
构造并在cmd里通过curl命令发送POST请求：
curl -X POST -d "flag=ok" http://target/vi.php
