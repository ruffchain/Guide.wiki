#### Ruffchain  智能合约操作指南v2.1

DApp 的全称是 Decentralized Application ，是去中心化应用的中文缩写。DApp是基于区块链底层开发平台建立的，可以理解为是升级版的App。Ruffchain是支持 js 的区块链开发平台，Ruffchain节点内置RuffVM运行 js 智能合约。

目前提供对链操作API包括：

-  bcTransfer方法：对链的账号进行转账
-  bcDBCreate方法：创建数据库
-  bcDBSet方法：数据库增删改操作
-  bcDBGet方法：数据库内部查询 

**编写合约**

参考<https://github.com/ruffchain/Shepherd/tree/master/programs/contract>

**部署合约**

启动Shepherd CLI后，运行

```
setUserCode path_to_index.js fee
Example:
$ setUserCode /tmp/index.js 1.5
```

部署成功后，Dapp地址即为部署账号地址。

注：

1）当设定fee＜实际花销fee，则交易失败，消耗的Gasfee归矿工所有。发起方设定Gasfee≥实际花销Gasfee，则没用掉的Gasfee会退回给交易发起方，依然按原价兑换成RUFF返还。

2）fee计算公式：0.2RUFF+（100✖️18✖️204✖️字节数）/1e9 RUFF

**调用合约**

```
runUserMethod DAppaddress amount fee action params
Example:
$ runUserMethod 16FRb5uaPytUBQx15RUBthz7wgViHokzEy 100 0.2 doTransfer 100
```

注：

1）当设定fee＜实际花销fee，则交易失败，消耗的Gasfee归矿工所有。发起方设定Gasfee≥实际花销Gasfee，则没用掉的Gasfee会退回给交易发起方，依然按原价兑换成RUFF返还。

2）fee计算公式如下：0.1RUFF（初始费用）+API调用费用

- 系统币转账 bcTransfer: 0.1RUFF
- 创建数据库 bcDBCreate: 0.1RUFF
- 数据库增删改操作 bcDBSet: 0.0012RUFF ✖️字节数
- 数据库内部查询 bcDBGet:  0.0012RUFF

**查询合约**

```
 getUserCode address
 Example:
 $ getUserCode 16FRb5uaPytUBQx15RUBthz7wgViHokzEy
```

**示例**

splitTransfer是用js编写的一款在Ruffchain Testnet平台上运行的DApp，该DApp可自动实现转账一笔钱并平分至两个Ruffchain Testnet账号。我们可以通过该示例，完成部署和调用操作：

```
// 生成示例合约,获取合约路径
git clone https://github.com/ruffchain/Shepherd.git

cd Shepherd/programs/contract/splitTransfer

npm install

npm run build


// 导入秘钥、配置节点IP和端口，启动 CLI
./rfccli --secret xxxxxx(私钥) --host 45.33.32.138 --port 18089

// 部署示例合约
setUserCode /tmp/index.js 1.5

// 调用合约
runUserMethod 1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79 10 0.2 doTransfer 10

// 查询合约
getUserCode 1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79

```

 **合约开发常见问题**

------

1.合约支持哪种开发语言？

Js。

2.合约支持哪些方法？

目前支持对链操作API：bcTransfer、bcDBCreate、 bcDBSet和bcDBGet方法

3.如何编写合约？

请参考<https://github.com/ruffchain/Shepherd/tree/master/programs/contract>

4.无法下载示例合约源码？

原因：系统没有安装git。

解决方案：

- mac用户将gitclone指令复制到cmd后系统会自动下载xcode，下载完成后可在cmd中执行指令
- windows用户需到https://gitforwindows.org/下载gitbash，在gitbash客户端执行gitclone指令