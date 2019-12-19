Hot Pocket contains a built-in mechanism for user input billing, called **Appbill**. Appbill can be enabled by contract developers if they wish to subject user inputs to payment verification but don't want to write a custom implementation.

#### Enabling Appbill
By default Appbill is not enabled. You can enable it by changing the `appbill` config setting value to `appbill`.

   ```
   {
    ...
    "binary": "",
    "binargs": "",
    "appbill": "appbill",  <-- Set the value to "appbill". Leave it blank to disable appbill.
    "appbillargs": "",
    ...
   }
   ```
**Note:** When hpcore is compiled, `appbill` binary is also placed inside hpcore build directory. The appbill binary needs to be placed in the contract `bin` directory for appbill to work.

**Contract developers can provide their own app bill implementation by adhering to a predefined appbill execution modes within their contract. That specification will be published in the future.**

#### Loading currency
User accounts can be credited with currency with the following:

1. Build hpcore. appbill binary will be created in hpcore build directory.
1. Change your work dir to `contract_dir/statehist/0/data`
1. Create an empty file named `appbill.table`
1. Execute `hpcore/build/appbill --credit <user pubkey hex> <credit amount>` (Credit amount can be negative as well)
1. Multiple accounts can also be credited at once: `hpcore/build/appbill --credit pubkey1 cred1 pubkey2 cred2` etc...

Appbill offers more command line switches to different tasks.

#### Checking balance
`appbill --check <user pubkey hex>`
Response: `{ "pubkey": <balance> }`

Balance of multiple users can also be checked at once: `hpcore/build/appbill --balance pubkey1 pubkey2` etc...

#### Input charge
When hpcore runs, it will check the user submitted inputs against their account balances. Inputs are charged at **1 coin per byte**. At least a minimum balance of 1 should remain in the account after processing the input. Check will fail if input cannot be processed with the available balance.