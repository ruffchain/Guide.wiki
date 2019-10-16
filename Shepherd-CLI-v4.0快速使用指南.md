## Shepherd CLI v4.0快速使用指南


## 安装

------

Shepherd CLI支持常用的操作系统，比如 Mac OSX，Linux 和Windows。

**建议在终端直接使用下面的命令快速安装：**

注：Windows系统用户需安装git bash（下载地址https://gitforwindows.org/），所有操作在git bash中执行。

### 准备工作

**1.下载CLI源码**

克隆源码:

```
git clone https://github.com/ruffchain/Shepherd.git
```

**2.安装运行环境（Node 8.11.2）**

若已安装Node 8.11.2版本，则此步可跳过。

Mac、Linux系统：

1）安装nvm：

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
```

注：第一次安装nvm，执行完成该指令后请执行source ~/.nvm/nvm.sh指令后再进行下一步操作

2）安装Node 8.11.2：

```
nvm install 8.11.2
```

3）若已安装Node其他版本，请将Node默认运行版本设置为8.11.2：

```
nvm alias default 8.11.2
```

Windows系统下：

1) 下载Node 8.11.2安装包进行安装:https://nodejs.org/download/release/v8.11.2/

2) 若已安装Node其他版本，请将Node默认运行版本设置为8.11.2

### 安装CLI

**进入Shepherd CLI目录：**

```
cd Shepherd/programs/wallet
```

**安装npm：**

```
npm install
```

### 升级CLI

针对已经安装CLI v1.0和CLI v2.0版本的开发者，仅需在安装目录下，执行以下操作即可完成升级：

```
git pull //获取更新
npm install  //安装更新
```

### 卸载CLI

直接删除删除安装目录即可

## 快速入门

------

### 创建Keystore

输入创建的Keystore文件名指令后输入密码（至少8位），系统会自动创建一个包含私钥的Keystore文件

```
./rfccli --createKeyStore XXXX（自定义）.json 
 password ›     
```

若已有私钥，可通过以下指令输入密码（至少8位）后生成Keystore

```
./rfccli --secret xxxxxx(私钥) --createKeyStore XXXX（自定义）.json
password ›
```

### 启动CLI

导入Keystore、配置连接的节点IP和端口：

```
./rfccli --keyStore xxxxxx(Keystore路径) --host 45.33.32.138 --port 18089 
```

注意：默认关闭debug模式，增加命令行参数-v|––verbose可打开debug模式，查看发包信息：

```
./rfccli --keyStore xxxxxx(Keystore路径) --host 45.33.32.138 --port 18089 -v
```

### 解锁Keystore

发起任意链上交易（查询指令不需要解锁Keystore），必须先解锁Keystore：

```
unlock //默认5min后自动锁定
unlock XXX  //输入解锁时间(s)
unlock 0 //默认不锁定
```

### 常用指令

**基础查询**

- 查询当前连接的节点IP和端口、当前地址、当前私钥

  ```
  info
  ```

- 查询当前地址

  ```
  getAddress  
  ```

- 查询当前地址余额

  ```
  getBalance
  ```

- 查询任意地址余额

  ```
  getBalance address
  Example:
  $ getbalance 1Bbruv7E4nP62ZD4cJqxiGrUD43psK5E2J
  ```

- 查询当前出块节点列表

  ```
  getMiners
  ```

- 查询当前候选节点列表

  ```
  getCandidates
  ```

- 查询该账号连接的P2P网络节点列表，最多展示8个节点

  ```
  getPeers 
  ```

- 查询区块信息

  ```
  getBlock blocknumber|hashvalue|'latest' false|true(contain transactions?)
  Example:
  $ getblock 1 false
  ```

- 查询交易信息

  ```
  getReceipt txhash
  Example:
  $ getReceipt c6f697ee409e40db10bbd2533cea35f8e95dc9e92ef360ee5bbd0a2638be98b7
  ```

- 查询账号nonce

  ```
  getNonce address
  Example:
  $ getNonce 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg
  ```

**创建新地址**

- 生成新地址、公钥和私钥

  ```
  createKey 
  ```

**转账**

- 系统RUFF测试币转账，fee请设置为≥0.1

  ```
  transferTo address amount fee
  Example:
  $ transferTo 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg 1000 0.1
  ```

**冻结**

- 冻结RUFF获取投票权，冻结后3天才可解冻，再次冻结RUFF后所得票数将自动追加给当前已投节点。fee请设置为≥0.1

  ```
  freeze amount fee
  Example:
  $ freeze 1000 0.1
  ```

**投票**

- 向候选节点列表投票，最多能向7个候选节点投票，每个候选节点会获得等量的投票权，fee请设置为≥0.1

  ```
  vote  [{"candidate address1","candidate address2"}] fee
  Example:
  vote ["13dhmGDEuaoV7QvwbTm4gC6fx7CCRM7VkY","1Bbruv7E4nP62ZD4cJqxiGrUD43psK5E2J"] 0.1
  ```

**解冻**

- 解冻部分/全部RUFF，解冻后相应已投票数将被自动撤销。

  ```
  unfreeze amount fee
  Example:
  $ unfreeze 1000 0.1
  ```

**查询所有候选节点得票数**

- 查询链的候选节点得票数

  ```
  getvote
  ```

**查询已投票情况**

- 查询该账户地址已投票的候选节点和票数

  ```
  getticket
  ```

**查询冻结情况**

- 查询该账户地址冻结RUFF数量和可解冻时间

  ```
  getstake
  ```

**创建普通Token**

- 创建普通Token，precision请设置为0~9，fee请设置为≥0.1

  Token名称不分大小写，长度3~12，只能使用字母和数字，不能使用超过3个数字
  
  ```
  createtoken tokenname [{"address":"","amount":""}] precision fee
  Example:
  $ createtoken token2 [{"address":"1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79","amount":"10000"}] 9 0.1
  ```

**查询普通Token余额**

- 查询任意地址已创建普通Token余额

  ```
  getTokenbalance tokenname address
  Example:
  $ getTokenBalance token2 1Bbruv7E4nP62ZD4cJqxiGrUD43psK5E2J
  ```

**普通Token转账**

- 已创建Token转账，fee请设置为≥0.1

  ```
  transferTokenTo tokenname address amount fee
  Example:
  $ transferTokenTo token2 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg 1000 0.1
  ```

**创建智能Token**

- 创建智能Token，0＜facor≤1，fee请设置为≥0.1，支持发行锁仓（可设置lock_amount和time_expiration，若无锁仓需求，可不填）

  ```
  createbancortoken tokenname [{"address":"","amount":"", "lock_amount":"","time_expiration":""},{"address":"","amount":"", "lock_amount":"","time_expiration":""}] facor nonliquidity cost fee
  Example:
  $ createbancortoken token2 [{"address":"1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79","amount":"10000"}] 0.5 100 100 0.1
  ```

**查询智能Token余额**

- 查询任意地址已创建智能Token余额

  ```
  getBancorTokenBalance tokenname address
  Example:
  $ getBancorTokenBalance token2 1Bbruv7E4nP62ZD4cJqxiGrUD43psK5E2J
  ```

**购买智能Token**

- 通过RUFF测试币购买已创建的智能Token，fee请设置为≥0.1

  ```
  buyBancorToken tokenname cost fee
  Example:
  $ buyBancorToken token2 100 0.1
  ```

**出售智能Token**

- 出售已有的智能Token换回RUFF测试币，fee请设置为≥0.1

  ```
  sellBancorToken tokenname amount fee
  Example:
  $ sellBancorToken token2 100 0.1
  ```

**智能Token空投**

- 智能Token创建者可最多向50个address进行智能Token空投，fee请设置为≥0.1

  ```
  transferBancorTokenToMulti tokenname [{"address":"","amount":"" }] 0.1   //通过读取设置的参数执行空投指令
  Example:
  $ transferBancorTokenToMulti token2  [{"address":"16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg","amount":"10000"},{"address":"1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79","amount":"100"}] 0.1
  
  transferBancorTokenToMulti tokenname airdrop.json 0.1   //通过读取wallet目录下的airdrop.json文件执行空投指令
  airdrop.json：
  [{
    "address": "",
    "amount": ""
    },
    {
    "address": "",
    "amount": ""
     }
   ]
  Example：
   $ transferBancorTokenToMulti tokenname airdrop.json 0.1
    [{
    "address": "159ueJXY2cBK78pjrsJXwhPGsWfJTJeik1",
    "amount": "10"
      },
      {
    "address": "1Bbruv7E4nP62ZD4cJqxiGrUD43psK5E2J",
    "amount": "10"
       }
     ]
  ```
**查询智能Token准备金率、当前准备金量和当前流通量**

- 查询智能Token准备金率

  ```
  getBancorTokenFactor tokenname 
  ```

- 查询智能Token当前准备金量

  ```
  getBancorTokenReserve tokenname
  ```

- 查询智能Token当前流通量

  ```
  getBancorTokenSupply tokenname
  ```

**智能Token转账**

- 已创建Token转账，fee请设置为≥0.1

  ```
  transferBancorTokenTo tokenname address amount fee
  Example:
  $ transferBancorTokenTo token2 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg 1000 0.1
  ```

**部署合约**

- 部署js合约，fee请设置为≥0.2RUFF+（100✖️18✖️204✖️字节数）/1e9 RUFF

  ```
  setusercode path_to_index.js fee
  Example:
  $ setusercode /tmp/index.js 15
  ```

**调用合约**

- 调用已部署的合约，fee请设置为≥0.1RUFF（初始费用）+API调用费用

  - 系统币转账 bcTransfer: 0.1RUFF
  - 创建数据库 bcDBCreate: 0.1RUFF
  - 数据库增删改操作 bcDBSet: 0.0012RUFF * 字节数
  - 数据库内部查询 bcDBGet:  0.0012RUFF
  
  ```
  runusermethod DAppaddress amount fee action params
  Example:
  $ runusermethod 16FRb5uaPytUBQx15RUBthz7wgViHokzEy 0 0.2 doTransfer 100
  ```

**查询合约**

- 查询已部署的合约

  ```
   getUserCode address
   Example:
   $ getUserCode 16FRb5uaPytUBQx15RUBthz7wgViHokzEy
  ```

- 查询合约表的数据

  ```
  getusertable contractname tablename keyname
  Example:
  $ getusertable 113XZcoRGHgWj3iywi1Lc6jGvp2mzG1RTo IotDemo state
  ```

**查询节点信息**

- 查询节点信息

  ```
  getNodeInfo
  ```

- 查询节点p2p网络连接信息

  ```
  getNodeInfo
  ```

- 查询节点处理块/交易的信息

  ```
  getProcessInfo
  ```

- 查询节点对p2p网络，块同步，交易同步，RPC请求处理的贡献

  ```
  getContribInfo
  ```

**BP注册**

- 在账户余额＞300万RUFF时且已部署BP节点docker时才可成功执行该指令

  ```
  register amount name ip url location fee
  Example:
  $ register 3000000 node-test 10.23.23.103 http://bigboss.com Shanghai 0.1
  ```

**BP注销**

- BP注册成功3个月后才可成功执行该指令

  ```
  unregister address fee
  Example:
  $ unregister 154bdF5WH3FXGo4v24F4dYwXnR8br8rc2r 0.1
  ```

**帮助**

- 查看以下指令格式和示例：getBalance、getBlock、getReceipt、getNonce、transferTo、createToken、transferTokenTo、getTokenBalance、createBancorToken 、buyBancorToken 、sellBancorToken、freeze、vote、unfreeze、setusercode、runusermethod

  ```
  help COMMAND 
  Example:
  $ help getReceipt
  ```

### 退出CLI

输入以下任一command均可退出

```
  exit               

  quit              

  q    
```

### 示例

```
// 导入秘钥、配置节点IP和端口，启动 CLI
./rfccli --keyStore test1.json --host 45.33.32.138 --port 18089

// 获取默认地址余额
getBalance

// 创建新地址
createKey

// 向上一步创建的地址转1000个RUFF，同时花费0.1个RUFF作为矿工奖励
transferTo adress 1000 0.1

// 查询当前地址余额
getBalance

// 查询接收方地址余额
getBalance address

// 查询转账交易
getReceipt txhash 

// 退出 CLI
 exit               
```

## CLI操作常见问题

------

1.无法下载CLI源码？

原因：系统没有安装git。

解决方案：

- mac用户将gitclone指令复制到cmd后系统会自动下载xcode，下载完成后可在cmd中执行指令
- windows用户需到https://gitforwindows.org/下载gitbash，在gitbash客户端执行gitclone指令

2.安装node8.11.2版本提示失败？

原因：系统首次安装nvm。

解决方案：

- 方案1：系统首次安装nvm后执行指令source ~/.nvm/nvm.sh
- 方案2：https://nodejs.org/download/release/v8.11.2/  下载系统对应版本安装包  

3.CLI执行getbalance等指令出现wrong result、null？

原因：peer节点出现故障

解决方案：切换另外其他的Peer节点


