**注意：在阅读本指南前，请在RuffChain区块链浏览器申请免费测试账号并获取免费的测试币。**

### 安装

------

Shepherd CLI支持常用的操作系统，比如 Mac OSX，Linux 和Windows。

**建议在终端直接使用下面的命令快速安装：**

注：Windows系统用户需安装git bash（下载地址https://gitforwindows.org/），所有操作在git bash中执行。

#### 准备工作

**1.下载CLI源码**

克隆源码:

```
git clone https://github.com/ruffchain/Shepherd.git
```

**2.安装运行环境（Node8.11.2）**

若已安装Node8.11.2版本，则此步可跳过。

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

#### 安装CLI

**进入Shepherd CLI目录：**

```
cd Shepherd/programs/wallet
```

**安装npm：**

```
npm install
```

#### 卸载CLI

直接删除删除安装目录即可

### 快速入门

------

#### 启动CLI

导入秘钥、配置连接的节点IP和端口（目前默认提供2个节点IP和端口）：

```
./rfccli --secret xxxxxx(私钥) --host 40.73.1.241 --port 18089
```

```
./rfccli --secret xxxxxx(私钥) --host 139.219.184.44 --port 18089
```

注意：默认关闭debug模式，增加命令行参数-v|–verbose可打开debug模式，查看发包信息：

```
./rfccli --secret xxxxxx(私钥) --host 40.73.1.241 --port 18089 --v
```

```
./rfccli --secret xxxxxx(私钥) --host 139.219.184.44 --port 18089 --verbose
```

#### 常用指令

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

- 查询P2P网络节点列表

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

- 系统Sys测试币转账，fee请设置为0.001

  ```
  transferTo address amount fee
  Example:
  $ transferTo 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg 1000 0.001
  ```

**创建普通Token**

- 创建普通Token，fee请设置为0.001

  ```
  createtoken tokenname [{"address":"","amount":""}] fee
  Example:
  $ createtoken token2 [{"address":"1EYLLvMtXGeiBJ7AZ6KJRP2BdAQ2Bof79","amount":"10000"}] 0.001
  ```

**查询普通Token余额**

- 查询任意地址已创建普通Token余额

  ```
  getTokenbalance tokenname address
  Example:
  $ getTokenBalance token2 1Bbruv7E4nP62ZD4cJqxiGrUD43psK5E2J
  ```

**普通Token转账**

- 已创建Token转账，fee请设置为0.001

  ```
  transferTokenTo tokenname address amount fee
  Example:
  $ transferTokenTo token2 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg 1000 0.001
  ```

**创建智能Token**

- 创建智能Token，0＜facor≤1，fee请设置为0.001

  ```
  createbancortoken tokenname [{"address":"","amount":""}] facor nonliquidity cost fee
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

- 通过Sys测试币购买已创建的智能Token，fee请设置为0.001

  ```
  buyBancorToken tokenid cost fee
  Example:
  $ buyBancorToken token2 100 0.001
  ```

**出售智能Token**

- 出售已有的智能Token换回Sys测试币，fee请设置为0.001

  ```
  sellBancorToken tokenid amount fee
  Example:
  $ sellBancorToken token2 100 0.001
  ```

**查询智能Token准备金率、当前准备金量和当前流通量**

- 查询智能Token准备金率

  ```
  getBancorTokenFactor tokenid 
  ```

- 查询智能Token当前准备金量

  ```
  getBancorTokenReserve tokenid
  
  ```

- 查询智能Token当前流通量

  ```
  getBancorTokenSupply tokenid
  
  ```

**智能Token转账**

- 已创建Token转账，fee请设置为0.001

  ```
  transferBancorTokenTo tokenname address amount fee
  Example:
  $ transferBancorTokenTo token2 16ZJ7mRgkWf4bMmQFoyLkqW8eUCA5JqTHg 1000 0.001
  
  ```

**部署合约**

- 部署js合约，fee请设置为0.1298≤fee≤0.1524

  ```
  setusercode path_to_index.js fee
  Example:
  $ setusercode /tmp/index.js 0.13
  
  ```

**调用合约**

- 调用已部署的合约，fee请设置为0.002≤fee≤0.005

  ```
  runusermethod DAppaddress amount fee action params
  Example:
  $ runusermethod 16FRb5uaPytUBQx15RUBthz7wgViHokzEy 100 0.002 doTransfer 100
  
  ```

**帮助**

- 查看以下指令格式和示例：getBalance、getBlock、getReceipt、getNonce、transferTo、createToken、transferTokenTo、getTokenBalance、createBancorToken 、buyBancorToken 、sellBancorToken

  ```
  help COMMAND 
  Example:
  $ help getReceipt
  
  ```

#### 退出CLI

输入以下任一command均可退出

```
  exit               

  quit              

  q    

```

#### 示例

```
// 导入秘钥、配置节点IP和端口，启动 CLI
./rfccli --secret xxxxxx(私钥) --host 40.73.1.241 --port 18089

// 获取默认地址余额
getBalance

// 创建新地址
createKey

// 向上一步创建的地址转1000个测试币，同时花费0.1个测试币作为矿工奖励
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

### CLI操作常见问题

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

3.安装npm提示失败？

原因：系统node默认版本不是8.11.2版本。

解决方案：

执行指令，将系统node默认版本设置为8.11.2版本

```
nvm alias default 8.11.2

```

4.CLI导入私钥后，出现报错？

原因：没有导入秘钥，直接复制./rfccli --secret xxxxxx(私钥) --host 40.73.1.241 --port 18089

解决方案：将xxxxxx(私钥 ) 替换成在区块链浏览器创建账号的秘钥

5.CLI执行getbalance等指令出现wrong result、null？

原因：peer节点出现故障

解决方案：切换另外一个peer节点

- 40.73.1.241
- 139.219.184.44