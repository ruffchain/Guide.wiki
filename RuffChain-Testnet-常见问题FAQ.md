1.Testnet 数据不会保留到主网吧？

不会，Testnet环境会不定期重置。

2.Testnet 的SYS Token不会保留到主网吧？

不会。

3.Testnet 有多少个节点？节点地址是多少？

Testnet共有2个peer节点和6个miner节点。

peer节点地址：

- 40.73.1.241
- 139.219.184.44

miner节点地址：

- 139.217.133.187
- 139.217.129.248
- 139.219.141.143
- 40.73.1.14
- 42.159.86.15
- 40.73.100.56

4.目前支持任意节点加入吗？

不支持。

5.多长时间生产一个区块？

系统每10 秒产生一个区块。任何时刻，只有一个生产者被授权产生区块。最快10s区块不可逆。

6.出块节点顺序按照什么排序的？

在每个出块周期前系统算法自动进行排序。

7.共识机制是什么？

DPoS-bft。

8.Testnet 经济模型是什么？SYS Token是什么？

SYS Token是RuffChain Testnet内置的加密货币，是Testnet 生态系统内激励、消费和交易的基准。由于用户发起的交易或者智能合约会占用区块链底层的资源，所以需要为此付出一定的燃料费用（即Gas）。BP节点代表持币人生产区块（即打包交易），需要提供计算资源、确保了网络顺利运行，对持币人负责，同时获取打包激励。

- Gasfee
  - 系统交易（SYS Token转账、创建Token、创建智能Token、Token转账）Gasfee：0.001SYS
  - 合约部署Gasfee：0.1298 SYS-0.1524 SYS
  - 合约运行Gasfee：0.002 SYS~0.005 SYS
- 矿工激励：每个区块奖励12SYS+区块交易Gasfee总和

9.Gas是什么？

Gas是RuffChain Testnet上转账、发行Token、合约操作的基础单位，Gas费用通过SYS Token来计量。Gas定价主要基于以下两个部分：

- 合约计算：消耗的计算资源。
- 存储：存储的费用。

1SYS=1,000,000,000Gas

10.如何获取SYS Token？

在区块链浏览器点击创建账号后，点击领取Token即可获得1000个SYS Token用于测试。

11.Testnet 经济模型与主网经济模型一致吗？

与主网经济模型无关，仅适用于Testnet。

12.SYS Token与RUFF币有关系吗？

没有，SYS Token是RuffChain Testnet 的测试币，与RUFF币无关。

13.普通Token和智能Token有什么区别？

普通Token即传统Token；智能Token是以SYS Token作为准备金发行的，支持Bancor协议流通兑换的Token。

 其他问题

------

1.测试发现bug，如何提交bug？

请在https://github.com/ruffchain/ChainNode/issues 提交

2.如何反馈期望产品feature？

请在https://github.com/ruffchain/ChainNode/issues 提交

3.项目目前开源了吗？

已经开源，请点击查看https://github.com/ruffchain/