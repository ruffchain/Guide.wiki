 DApp 的全称是 Decentralized Application ，是去中心化应用的中文缩写。DApp是基于区块链底层开发平台建立的，可以理解为是升级版的App。RuffChain是支持 js 的区块链开发平台，RuffChain节点内置RuffVM运行 js 智能合约。

Testnet版本提供对链操作API： bcTransfer方法，该方法可实现对链的账号进行转账操作。

**编写合约**

参考<https://github.com/ruffchain/Shepherd/tree/master/programs/contract>

**部署合约**

启动Shepherd CLI后，运行

```
setusercode path_to_index.js fee
Example:
$ setusercode /tmp/index.js 0.13
```

部署成功后，Dapp地址即为部署账号地址。

注： 0.1298≤fee≤0.1524

**调用合约**

```
runusermethod DAppaddress amount fee action params
Example:
$ runusermethod 16FRb5uaPytUBQx15RUBthz7wgViHokzEy 100 0.002 doTransfer 100
```

注：0.002≤fee≤0.005

**示例**

splitTransfer是用js编写的一款在RuffChain Testnet平台上运行的DApp，该DApp可自动实现转账一笔钱并平分至两个RuffChain Testnet账号。我们可以通过该示例，完成部署和调用操作：

```
// 生成示例合约,获取合约路径
git clone https://github.com/ruffchain/Shepherd.git

cd Shepherd/programs/contract/splitTransfer

npm install

npm run build


// 导入秘钥、配置节点IP和端口，启动 CLI
./rfccli --secret xxxxxx(私钥) --host 40.73.1.241 --port 18089

// 部署示例合约
setusercode /tmp/index.js 0.13

// 调用合约
runusermethod 1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79 10 0.002 doTransfer 10

```

 **合约开发常见问题**

------

1.合约支持哪种开发语言？

Js。

2.合约支持哪些方法？

目前支持对链操作API：bcTransfer方法，后续会支持更多方法，敬请期待。

3.如何编写合约？

请参考<https://github.com/ruffchain/Shepherd/tree/master/programs/contract>

4.无法下载示例合约源码？

原因：系统没有安装git。

解决方案：

- mac用户将gitclone指令复制到cmd后系统会自动下载xcode，下载完成后可在cmd中执行指令
- windows用户需到https://gitforwindows.org/下载gitbash，在gitbash客户端执行gitclone指令