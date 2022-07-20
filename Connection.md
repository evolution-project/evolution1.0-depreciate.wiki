# How to connect cli wallet with remote daemon

* Go to https://github.com/evolution-project/evolution1.0-depreciate/releases/ download the version
  for windows or linux and extract it

* Inside the extracted folder copy your 2 wallet files: walletName , walletName.keys

* Create a `.cmd` file here in folder with following flags

  EvoxWallet.cmd

`@echo off
 START "EvoX Remote Wallet" C:\Users\user\Desktop\windows-release-v0.1.0.6\evolution-wallet-cli --trusted-daemon --daemon-address oracle1.evolution-network.org:52922 --wallet-file=C:\Users\user\Desktop\windows-release-v0.1.0.6\wallet1`

* Command explained

1. First part is the path to evolution-wallet-cli / evolution-wallet-cli.exe
2. Second part is remote node address and port
3. Third is the path to the wallet file in our case the wallet name is `wallet1`

* When you are done editing the `.cmd` file save it and run it, it will start to sync the wallet with remote node.

* After FULL sync the wallet can be use.

* Use `help` for wallet commands.