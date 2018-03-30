Oasis.Direct uses DSProxy that delagateCalls OasisDirectProxy contract. This has the following advantages over just simply calling a contract:

If the user (the specific Ethereum address) has already a Proxy, it will be used for all subsequent calls. If the user does not have a proxy, the first time the trade is made it will be created and then it will be subsequently used. The following diagram describes the exact execution calls:

![](https://drive.google.com/file/d/1eQ_mphHBXiYY3iJT826whQ_yUQq8kcDK/view?usp=sharing)