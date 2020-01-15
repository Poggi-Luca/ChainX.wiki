<!-- TOC GFM -->

* [Setup](#setup)
    * [ChainX Binary](#chainx-binary)
    * [Rust Environment for ink!](#rust-environment-for-ink)
    * [ink! CLI](#ink-cli)
* [Creating an ChainX ink! Project](#creating-an-chainx-ink-project)
* [Running a ChainX Node](#running-a-chainx-node)
* [Deploying Your Contract](#deploying-your-contract)
    * [安装插件](#安装插件)
    * [开始部署并调试](#开始部署并调试)
        * [1. 上传合约](#1-上传合约)
            * [UI](#ui)
            * [JS-SDK](#js-sdk)
        * [2. 实例化合约（部署合约）](#2-实例化合约部署合约)
            * [UI](#ui-1)
            * [JS-SDK](#js-sdk-1)
        * [3. 调用合约方法](#3-调用合约方法)
            * [UI](#ui-2)
            * [JS-SDK](#js-sdk-2)

<!-- /TOC -->

<img width="350" alt="image-20191114151019208" src="https://user-images.githubusercontent.com/59626126/72475137-97fc7100-37ea-11ea-9adc-63a780a49a99.png">

## Setup

### ChainX Binary

Please go to [chainx-org/ChainX](https://github.com/chainx-org/ChainX) to download the latest version of [ChainX v1.0.7-beta.1](https://github.com/chainx-org/ChainX/releases/tag/v1.0.7-beta.1).

### Rust Environment for ink!

Install Rust environment， please refer to [rust-lang.org/tools/install](https://www.rust-lang.org/tools/install) for details.

### ink! CLI

After the Rust environment is installed， install the command-line tool `cargo-contract` that facilitates the construction of contract projects. Note that please install [chainx-org/cargo-contract ink2.0 branch](https://github.com/chainx-org/cargo-contract/tree/ink2.0), instead of `paritytech/cargo-contract`.

```bash
$ cargo install --git https://github.com/chainx-org/cargo-contract --branch ink2.0 cargo-contract --force
```

## Creating an ChainX ink! Project

`chainx-org/cargo-contract` consists in `paritytech/cargo-contract`: the difference is that  `chainx-org/cargo-contract` uses custom `chainx-org/ink` ([ink2.0 branch](https://github.com/chainx-org/ink/tree/ink2.0)), instead of `paritytech/ink`.

Create a _flipper_ sample project:

```bash
$ cargo-contract contract new flipper
```

Run the test:

```bash
$ cd flipper
$ cargo +nightly test
```

Compile the WASM contract file:

```bash
$ cargo-contract contract build
```

Generate contract metadata，which is the contract ABI:

```bash
$ cargo-contract contract generate-metadata
```

A `metadata.json` file is generated in the `target` directory, which contains the necessary information to interact with the contract.

## Running a ChainX Node

Start a single node:

```bash
$ ./chainx --dev --default-log -d <specified_data_directory> --log=runtime=debug --no-telemetry --block-construction-execution=native --other-execution=native
```

For more information about to start a local node, you can read the [ChainX-Dev](https://github.com/chainx-org/ChainX/wiki/ChainX-Dev) wiki. Generally, a single node is sufficient for debugging contracts purpose.

## Deploying Your Contract

### Install the plugin

Click [Chainx Extension](https://chrome.google.com/webstore/detail/chainx-extension/dffjlgnecfafjfmkknpipapcbgajflge) to install the plugin.

> If the plugin cannot be installed because of the network, you can download the plugin compressed package in our [plugin distribution repository](https://github.com/chainx-org/chainx-extension-release) and load it in Chrome browser (please see at readme file on this repository).

After the installation is complete:

1. Switch network to test network

   1.	ChainX currently provides `wss://testnet.w1.org.cn/ws` as default node configuration
   2.	If you are using `ChainX Dev Mode`, you have to add localhost:`ws://localhost:<websocket>`

2. Create or import account

   <img src="images/contract-frontend/image-20191114175210101.png" alt="image-20191114175210101" style="zoom:50%;" />

3. If you select "Import Wallet", there is an option to directly import the private key in the upper right corner of the mnemonic page.

### Deployment and debug

The whole process is mainly divided into 3 steps:

1. Uploading of the contract on chain (Upload WASM file)
2. Instantiate of the contract (or deploy)
3. Call contract functions

All steps can be performed by UI (https://dapps.chainx.org.cn/), or by JS-SDK script.

#### Uploading of the contract on chain

##### UI

1. Open [Chainx Wallet](https://dapps.chainx.org.cn/) and switch to "Contract" page and "Contract Code" tab:

<img src="images/contract-frontend/image-20191114150242636.png" alt="image-20191114150242636" style="zoom: 25%;" />

2. 确保你合约目录的 `target` 目录存在编译好的 `wasm` 文件和 `json` 文件：

<img src="images/contract-frontend/WechatIMG567.png" alt="image-20191114120447447" style="zoom:25%;" />

3. 点击 UPLOAD WASM，并在表单中上传和填写相应的参数：

<img src="images/contract-frontend/image-20191114150517915.png" alt="image-20191114150517915" style="zoom:25%;" />

4. 点击 CONFIRM 之后，会调起插件对该上传交易进行签名，请输入账户密码并确认签名

5. 合约成功部署后显示如下（包含该合约所有的方法）：

<img src="images/contract-frontend/image-20191114151322439.png" alt="image-20191114151322439" style="zoom:25%;" />

##### JS-SDK

使用 js SDK 上传合约：

``` javascript
const { compactAddLength } = require('@chainx/util');
const code = compactAddLength(fs.readFileSync(path.resolve(__dirname, './erc20.wasm')));

const extrinsic = chainx.api.tx.xContracts.putCode(100000000, code);

let codeHash;

ex.signAndSend(Test, (error, result) => {
  console.log(error, result);
  if (result && result.result === 'ExtrinsicSuccess') {
    // 获取 codeHash
    codeHash = result.events.find(e => e.method === 'CodeStored').event.data;
  }
});
```

如果出现上传失败, 可能存在的原因有：

1. codehash 已存在，请复制提示的 codehash，并通过『Add existing code hash』上传合约代码
2. 账户余额不足，请保证上传帐号有足够多的 PCX
3. gasLimit 不够，请尝试提高 gasLimit 并重试

#### 2. 实例化合约（部署合约）

上一步的上传合约，只是简单的将合约代码存储在链上，还没有任何可以操作和调用的功能，所以接下来我们需要将这份合约进行实例化。

##### UI

1. 点击 Deploy 并填写实例化必要的参数：

<img src="images/contract-frontend/image-20191114152810561.png" alt="image-20191114152810561" style="zoom:25%;" />

调起插件之后，输入密码并确认签名即可实例化合约。

2. 合约部署成功之后，页面会自动跳转到『合约』页面，该页面如下图所示：

<img src="images/contract-frontend/image-20191114154411579.png" alt="image-20191114154411579" style="zoom:25%;" />

3. 若链上已经存在这个合约，可点击`ADD EXISTING CONTRACT`按钮，添加一个已经存在的合约。请注意在添加这个合约实例的时候需要同时提供这个合约的`abi.json`，若提供错误的abi，在调用时会造成selector错误，无法调用对应函数。

##### JS-SDK

使用 js SDK 实例化合约：

``` javascript
// 合约 abi
const erc20 = require('./erc20');
// 解析 abi
const Abi = require('@chainx/api-contract');

const abi = new Abi(erc20);
// 5GE7vwvDmKCCPrVLc9XZJAiAspM9LhQWbQjPvZ3QxzBUbhT7
const extrinsic = chainx.api.tx.xContracts.instantiate(
  1000,
  100000000,
  '0x5e71dc66c1527bf4047942c5ada9c5c59941bff8eb8b2d1a6d849306bfd52e93',
  abi.constructors[0](...), // 合约的构造函数
);

let contractAddress

ex.signAndSend(Test, (error, result) => {
  if (result && result.result === 'ExtrinsicSuccess') {
    // 获取 contractAddress
    contractAddress = result.events.find(e => e.method === 'Instantiated').event.data[1];
  }
});
```

#### 3. 调用合约方法

##### UI

<img src="images/contract-frontend/image-20191114155829408.png" alt="image-20191114155829408" style="zoom:25%;" />

方法执行成功后会在下方的结果区域显示相应的返回数据：

<img src="images/contract-frontend/image-20191114160022577.png" alt="image-20191114160022577" style="zoom:25%;" />

`total_supply` 与我们初始化合约的时候一致。至此我们的合约上传部署调用就完成了。

##### JS-SDK

使用 js SDK 调用合约方法：

``` javascript
const abi = new Abi(erc20);

const ex = chainx.api.tx.xContracts.call(
  '5GE7vwvDmKCCPrVLc9XZJAiAspM9LhQWbQjPvZ3QxzBUbhT7', // contract address
  0, // value
  10000000, // gas
  // 调用的函数
  abi.messages.transfer('5FvHGYk44FHZXznrhoskVyr2zGPYn5CpUXphRKM8eGRJZMtX', 10)
);

ex.signAndSend(Alice, (error, result) => {
  console.log(error, result);
});
```
