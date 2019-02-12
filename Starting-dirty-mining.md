**#### Download dirtydeeds-qt wallet**

[Windows wallet](https://github.com/dishonestJohn/dirtydeeds-source/releases/download/Betty/dirtydeeds-qt-windows.zip)

[Mac wallet](https://github.com/dishonestJohn/dirtydeeds-source/releases/download/Betty/DIRTYDEEDS-Qt.1.dmg)

**#### Open dirtydeeds-qt**
Select Tools -> Debug Console and type command

`setgenerate true -1`

_use a specific number of CPU cores, instead of -1_

Type `getmininginfo` to see the status:

{
  "blocks": 2197,

  "currentblocksize": 1000,

  "currentblocktx": 0,

  "difficulty": 0.1915443970304554,

  "errors": "",

  "genproclimit": -1,

  "networkhashps": 2083141,

  "pooledtx": 0,

  "testnet": false,

  "chain": "main",

  "generate": true,

  "hashespersec": 5085
}

**#### Type in Debug Console **

`setgenerate false`

_to stop mining_
