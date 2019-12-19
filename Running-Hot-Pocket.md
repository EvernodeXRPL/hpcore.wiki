This guide assumes you have already setup and compiled Hot Pocket as mentioned [here](https://github.com/HotPocketDev/core#steps-to-setup-hot-pocket). Following commands assume your shell is on the directory where Hot Pocket compiled binary lies.

### Display Hot Pocket version
`./hpcore version`

### Creating a contract directory
Hot Pocket is a consensus engine which can host a smart contract developed by you. You can develop your smart contract using any language. When Hot Pocket executes your contract, it saves the consensus ledger and other execution data of your contract in a special folder nominated by you. You can create this directory with the required structure using Hot Pocket.

1. `./hpcore new ~/mycontract`

   This will create a new 'mycontract' directory containing the required folder structure in your home directory. If you have an existing directory with the same name, Hot Pocket will complain.

1. Open up the file `~/mycontract/cfg/hp.cfg` in a text editor. This is the Hot Pocket contract configuration.

   ```
   {
    "version": "0.1",       // Hot Pocket version used to create this config file.
    "mode": "proposing",    // Whether to run hot pocket in "proposing" mode or "observing" mode.
    "pubkeyb64": "*******", // Generated base64 public key of the contract.
    "seckeyb64": "*******", // Generated base64 secret key of the contract.
    "keytype": "ed25519",   // Algorithm used for generating the keys.
    "binary": "",           // Absolute path to the contract binary.
    "binargs": "",          // Arguments to pass to the contract binary.
    "appbill": "appbill",   // The built-in user input biller. Leave blank to disable user input billing.
    "appbillargs": "",      // Custom args to pass to appbill.
    "listenip": "0.0.0.0",  // NIC IP addresses to listen to incoming connections.
    "peers": [],            // List of "ip:port" hosts which hosts replicas of your contract.
    "unl": [],              // Public keys of trusted hosts which hosts replicas of your contract.
    "peerport": 22860,      // Port for other peers hosting your contract to connect to.
    "pubport": 8080,        // Port for your contract users to connect to.
    "roundtime": 1000,      // Consensus proposal round time.
    "pubmaxsize": 0,        // Maximum user message size. 0 for unlimited.
    "pubmaxcpm": 100,       // Maximum user messages per minute. 0 for unlimited.
    "pubmaxbadmpm": 0,      // Maximum malformed/invalid user messages per minute. 0 for unlimited.
    "pubmaxcons": 0,        // Maximum user connections allowed. 0 for unlimited.
    "peermaxsize": 0,       // Maximum peer message size. 0 for unlimited.
    "peermaxcpm": 0,        // Maximum peer messages per minute. 0 for unlimited.
    "peermaxdupmpm": 0,     // Maximum duplicate peer messages per minute. 0 for unlimited.
    "peermaxbadmpm": 0,     // Maximum malformed/invalid peer messages per minute. 0 for unlimited.
    "peermaxbadsigpm": 0,   // Maximum peer messages with invalid signature per minute. 0 for unlimited.
    "peermaxcons": 0,       // Maximum peer connections allowed. 0 for unlimited.
    "loglevel": "info",     // Logging level (debug | info | warn | error)
    "loggers": [            // Active loggers. (console | file) Log files are created in contractdir/log/
      "console",
      "file"
    ]
   }
   ```

### Regenerating Hot Pocket contract signing keys
Hot Pocket uses signing keys to perform security checks on incoming peer messages. Hot Pocket automatically generates a signing key pair when you create new contract directory. However, you can regenerate a new pair if you wish to.

`./hpcore rekey ~/mycontract`

**WARNING:** _If you regenerate signing keys, you will have to distribute the new public key of this contract node to other peers._

### Running your contract
Finally, once you have configured everything about your contract you can run it via Hot Pocket so your contract can participate in consensus with other peers.

`./hpcore run ~/mycontract`

This will start hosting your contract. At this point, users of your contract can connect to the node and interact with your contract.
