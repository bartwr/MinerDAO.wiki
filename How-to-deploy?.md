3 Simple steps for deployment to Ethereum:

1. Convert Solity code to bytecode, for example using Atom or https://remix.ethereum.org/
2. Use MyEtherWallet (MEW) to deploy the code to the Ethereum Virtual Machine
3. Test it!

### I would follow https://github.com/bartwr/MinerDAO/wiki/How-to-deploy-via-Remix,-MetaMask-&-MEW%3F

____

For detailed information, see below.

## Convert Solidity code to bytecode using Atom

In this example we convert the [MinerDAO contract](https://github.com/bartwr/MinerDAO) to Ethereum using Atom.

1. Open Atom

2. Install Etheratom

![Install package: "Open installer"](https://i.imgur.com/lcrjsYs.png)

![Install Etheratom](https://i.imgur.com/Y3PvhHF.png)

4. Open `contract.sol`

5. `Ctrl + Alt + V`

6. Click: [Compile]

![Etheratom interface: Compule](https://i.imgur.com/gZu5VWc.png)

7. Give arguments to contract & click "Create"

In the case of [MinerDAO contract](https://github.com/bartwr/MinerDAO): full in an array of payout addresses. In example: ["0xb38dC6A1A4De7CeB0EDE9F2310dF70dDa8638e34"]

![Create contract](https://i.imgur.com/upnemBT.png)

## Convert Solidity code to bytecode using Remix

1. Go to https://remix.ethereum.org/

2. Copy -> Paste your code into the editor

3. Click the "Run" tab in the right side bar

![Run @ MEW](https://i.imgur.com/FpNhzwl.png)

4. Select as environment: "Javascript VM"

![Javascript VM environment](https://i.imgur.com/b9OUmTV.png)

5. Give the payout addresses as argument

Left from the "Create" button, full in an array of payout addresses. In example: `["0xb38dC6A1A4De7CeB0EDE9F2310dF70dDa8638e34"]`

![Constructor arguments](https://i.imgur.com/tEyanwS.png)

6. Now click "Create". It will give you detailed information afterwards.

![Result](https://i.imgur.com/BQx8u0i.png)

7. Click "Debug" button, next to constructor call

![img](https://i.imgur.com/S0JqNib.png)

8. 

## Use MyEtherWallet to deploy the code to Ethereum

1. Click "Contracts"

2. Click "Deploy contract"

![Deploy](https://i.imgur.com/VW7i5v0.png)

3. Login with your private key

![Login with private key](https://i.imgur.com/oFRPDH6.png)

4. Copy call data

![Call data](https://i.imgur.com/RzuPTGQ.png)
