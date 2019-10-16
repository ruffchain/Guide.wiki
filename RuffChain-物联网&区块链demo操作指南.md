### RuffChain 物联网+区块链demo操作指南

#### 概述

RuffChain物联网+区块链demo是应用在共享租房领域的物权交易业务实现，由控制节点客户端、物权交易合约和Shepherd CLI客户端组成。用户消费任意Token即可获取门禁设备的控制权，通过链上自动交易结算实现远程控制开门/关门，从而获得房间的使用权。

![image-20190530155950330](http://ww2.sinaimg.cn/large/006tNc79gy1g3jegskmibj319j0u07sv.jpg)

#### 业务主流程

- 1.用户通过CLI消费任意Token，获取门禁设备的控制权
- 2.用户通过CLI消费任意Token，调用物权合约实现远程开门
- 3.用户通过CLI消费任意Token，调用物权合约实现远程锁门

#### 产品特性

##### 控制节点客户端(适配Ruff RGWi5110网关)

- 区块链能力：每隔10s查询链上信息，同步最新门禁设备状态信息
- 物联网能力：根据交易控制门禁电源控制器继电器开关，实现开门锁门

##### 物权交易合约

- 创建订单信息
- 自动将任意用户远程开门/锁门消费的Token转账给系统账户
- 支持查询交易信息：门禁设备状态、门禁设备控制者账户

##### Shepherd CLI

- 合约所有者能够授予任何用户消费Token即可控制门禁控制器的能力
- 任意用户能够通过消费任意Token远程开门
- 任意用户能够通过消费任意Token远程锁门

#### 操作指南

##### 1.DApp部署

```
  //获取物权交易合约，生成物权交易合约
 git clone https://github.com/ruffchain/Shepherd.git
 cd Shepherd/programs/contract/splitTransfer
 npm install
 npm run build
 cp ./dist/index.js /tmp/
 
 //导入秘钥、配置节点IP和端口，启动 CLI，部署合约，获取合约地址(即部署账户地址)
 ./rfccli --secret xxxxxx(私钥) --host 40.73.1.241 --port 18089
 setUserCode /tmp/index.js 1.5

```

##### 2.控制节点客户端部署(适配Ruff RGWi5110网关)

```
 //为5110配置网络，获取5110网关IP地址
 ifconfig

 //获取控制节点客户端
 git clone https://github.com/ruffchain/iot-chain-client
 
 //在客户端安装目录下，配置合约地址
 cd iot-chain-client/src
 修改 index.js 文件中的CONTRACT_ADDR
 var CONTRACT_ADDR = 'xxxxxx(合约账户地址)'
 
 //部署控制节点客户端
cd iot-chain-client 
rap deploy -s xxxxxx(5110网关IP地址)
```

##### 3.合约部署者授予任何用户消费Token即可控制门禁设备的能力

```
runUserMethod xxxxxx(合约地址) 0 0.2 doSetDB test
```

##### 4.任意用户通过消费任意Token远程开门/锁门

```
//获取门禁设备控制权
runUserMethod xxxxxx(合约地址) 0 0.2 doSetOwner test//成功则为lock状态

//远程开门
runUserMethod xxxxxx(合约地址) 0 0.2 doUnlock test

//远程锁门
runUserMethod xxxxxx(合约地址) 0 0.2 doLock test
```

##### 5.查询相关信息

```
// 查看合约信息
getUserCode xxxxxx(合约地址)

// 获取门禁设备所有者信息
getUserTable xxxxxx(合约地址) IotDemo owner

// 获取门禁设备状态信息
getUserTable xxxxxx(合约地址) IotDemo state
```


