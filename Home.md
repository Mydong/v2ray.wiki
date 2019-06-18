### 备份

使用 root 用户输入下面命令安装或卸载
```
bash <(curl -s -L https://git.io/v2ray.sh)
```
如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl
> ubuntu/debian 系统安装 Curl 方法: `apt-get update -y && apt-get install curl -y`

> centos 系统安装 Curl 方法: `yum update -y && yum install curl -y`

安装好 curl 之后就能安装脚本了

备注：安装完成后，输入 v2ray 即可管理 V2Ray
如果提示你的系统不支持此脚本，那么请尝试更换系统

为了避免由于不可抗拒的原因所造成本人主动删除脚本，所以建议请将本脚本 Fork 一份
备份地址： https://github.com/233boy/v2ray/fork 
安装方法，确保你已经 Fork 了脚本，将 233boy 修改成你的 Github 用户名
```
git clone https://github.com/233boy/v2ray -b master
cd v2ray
chmod +x install.sh
./install.sh local
```
如果提示 git 命令不可用，那就自己安装咯，不会安装啊？我也不知道啊。哈哈

### 及时更新脚本
为确保你能愉快使用，请留意使用 v2ray update.sh 命令来更新管理脚本。
脚本难免会有 BUG，所以建议有空就检查一下更新情况。
