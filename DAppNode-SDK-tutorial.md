This tutorial will show you how to turn the Status-go server into a DAppNode package (DNP)

## 1. Installing the tools
### 1.1 Pre-requisites
If you don’t have it installed yet, you need to install Node.js in your laptop.

Last stable version of Node.js (or 8.12.0) works just fine. 

You will also need docker and docker-compose.

### 1.2 Install DAppNode SDK

Repo: [DAppNode SDK](https://github.com/dappnode/DAppNodeSDK)

```
npm install -g @dappnode/dappnodesdk
```

## 2. SDK introduction

- Introduction to SDK

DAppNodeSDK is a tool to make as simple as possible the creation of new dappnode packages. It helps to initialize and publish an Aragon Package Manager Repo in the ethereum mainnet.

We have deployed a public APM (Aragon Package Manager) registry in which anyone can create their own APM repository: public.dappnode.eth

- Manifest

[DAppNode-packages-manifest](https://github.com/dappnode/DAppNode/wiki/DAppNode-packages-manifest)

- Command line

```
$ dappnodesdk --help

  Usage: dappnodesdk [options]

  Options:

    init            Initialize a new DAppNodePackage Repository
    build           build a new version (only generates the ipfs hash)
    publish <type>  Publish a new version of the package in an Aragon Package Manager Repository. Type: [ major | minor | patch ]
    gen_manifest    Generate a new manifest based on a existing docker-compose.yml
    gen_compose     Generate a new docker-compose.yml based on a existing dappnode_package.json
    -h, --help      output usage information

```
- Workflow
<p align="center">
  <img src="https://github.com/dappnode/DAppNodeSDK/blob/3ce05459ec640e39adf56000375e835b1c6bb7ca/doc/DappnodeSdkFlow.png" alt="development workflow" width="250" />
</p>

## 3. Creating the DNP

Creating a DNP involves dockerizing your decentralized application and using the existing provided services instead of other centralized providers. 

**Note this step is completely specific to your DApp.** 

A DNP project folder must contain these files:

```
.
├── build/
|   ├── Dockerfile
|   └── src
├── docker-compose.yml
├── dappnode_package.json
├── your-dnp-avatar.png
```

- A JSON manifest `dappnode_package.json` where the DNP's information and metadata are specified.
```js
{
  "name": "your-dnp.public.dappnode.eth",
  "version": "0.0.1",
  "description": "Your amazing DNP",
  "avatar": "/ipfs/QmQbwD61LSo9BGN6qfxPzEJQtuB1J9bvHXPcByWjMU3YyF",
  "image": {
    "path": "your-dnp.public.dappnode.eth_0.0.1.tar.xz",
    "hash": "/ipfs/QmNi5ys4NgnyGPrbmTBt65tpEdNJcyu7KhA8ofXhkTu2Rk",
    "size": 15174122,
    ... # docker-compose rules
  },
  ...  # metadata
}
```
- A bare-bones docker-compose.yml to build the docker image.
```yaml
version: '3.4'
services:
    your-dnp.public.dappnode.eth:
        image: 'your-dnp.public.dappnode.eth:0.0.1'
        build: ./build
```
- A build folder with the DNP's source code.
- An avatar to be shown in the UI.

### 3.1 Example DNPs

- Simple DNP depending on Core DNPs [DAppNodePackage-vipnode](https://github.com/dappnode/DAppNodePackage-vipnode)
- Blockchain Node [DAppNodePackage-goerli-geth](https://github.com/dappnode/DAppNodePackage-goerli-geth)
- GoLang application [DAppNodePackage-swarm](https://github.com/dappnode/DAppNodePackage-swarm)
- NodeJS application [DNP_ETHFORWARD](https://github.com/dappnode/DNP_ETHFORWARD)
- Self-deployed P2P application [DAppNodePackage-matrix](https://github.com/dappnode/DAppNodePackage-matrix/blob/master/build/Dockerfile)

#### 3.1.1 Vipnode DNP

This example is chosen merely because it's simplicity and dependency on DAppNode's core DNPs. You can review the other DNP examples which contain other types of applications.

The first step is to understand what your DApp needs and depends on. Let's do this for the Vipnode DApp, an incentivization layer to connect fullnodes and lightnodes in exchange for micropayments based on successful connections duration.
1. It needs to connect to an Ethereum node via the JSON RPC to edit the whitelist of light nodes.
2. It needs to access the nodekey of the node to identify it.

Note that Vipnode is a process that must be running permanently and with uninterrupted connection to the node. This is why Vipnode must be a DNP and cannot be a DWeb.

Now it's time to translate the above two requirements:

1. The Vipnode binary accepts a `--rpc` flag. We will use this to connect the DAppNode's full node available at the generalized url `my.ethchain.dnp.dappnode.eth`.
```
# Dockerfile's ENTRYPOINT
vipnode (...) --rpc=http://my.ethchain.dnp.dappnode.eth:8545
```
2. Accessing the nodekey can be done by giving the Vipnode docker container access to the ethchain's volume via an external docker volume. The ethchain's volume name is `dncore_ethchaindnpdappnodeeth_data` so we must declare the external docker volume mapping in the manifest, and tell the binary where to find the nodekey
```js
# dappnode_package.json
{
  ...
  "image": {
    ...
    "external_vol": [ "dncore_ethchaindnpdappnodeeth_data:/app/.ethchain:ro" ]
  },
}
```
```
# Dockerfile's ENTRYPOINT
vipnode (...) --nodekey=/app/.ethchain/network/key
```

With these lines, the DAppNode integration is completed. The rest of the code is inherited from the default Vipnode build and other necessary metadata.

## 4. Build

Once you have tackled all the issues try building the package. This command only generates the IPFS Hash to be able to install it without needing to create the APM Repo. It will allow you to test the package in any DAppNode before publishing the package.
```
$ dappnodesdk build
```

## 5. Publish
Once you have successfully tested the package using its IPFS hash, it's time to publish it.

### 5.1 What does it mean to publish a DNP?
In DAppNode we favour the use of Aragon Package Manager (APM) smart contract. To publish a DNP means sending transaction to the a registry contract and link a semver version to the IPFS hash of the manifest of the package. 

### 5.2 Let's publish our DNP
The publish command does the build of the image and shows a transaction data to be able to publish the package. The first time it will create the repository. Otherwise, it will update of it.

__To be able to update a repository you must be the authorized dev.__

The script increases the current version of the repository based on the specified type (patch, minor, major), unless a version hasn't yet been published

```
$ dappnodesdk publish < patch | minor | mayor >
```

for more information about versioning check [semver](https://semver.org/)

Please take in account that the package version is not the internal version of the package you want to upload. We use Aragon package manager, and it only lets starting with version 1 and increment one by one. Valid initial versions are 1.0.0, 0.1.0 or 0.0.1