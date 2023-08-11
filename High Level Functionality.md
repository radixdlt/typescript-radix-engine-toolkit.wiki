This page describes some of the high-level functionality of the Radix Engine toolkit and shows examples of how various concepts in the toolkit can be used together to construct manifests and transactions that can be submitted to the network. 

## Building Manifests

The Radix Engine Toolkit comes with a manifest builder which is heavily inspired by the builder present in the Scrypto repository and commonly seen in unit tests. This manifest builder has an ID allocator which allows users of the builder to not specify the ids for various buckets and proofs created in the manifest. Additionally, the manifest builder is able to handle blobs in a more developer friendly way for instructions such as `PublishPackage`.

The following example constructs a transaction manifest for a resource transfer where some tokens are withdrawn from an account, put in a bucket, and the deposited into another account.

```ts
import {
    ManifestBuilder,
    address,
    bucket,
    decimal,
} from "@radixdlt/radix-engine-toolkit";

let manifest = new ManifestBuilder()
    .callMethod(
        "account_sim1q3cztnp4h232hsfmu0j63f7f7mz5wxhd0n0hqax6smjqznhzrp",
        "withdraw",
        [
            address(
                "resource_sim1qf7mtmy9a6eczv9km4j4ul38cfvap0zy6juuj8m8xnxqlla6pd"
            ),
            decimal(10),
        ]
    )
    .takeAllFromWorktop(
        "resource_sim1qf7mtmy9a6eczv9km4j4ul38cfvap0zy6juuj8m8xnxqlla6pd",
        (builder, bucketId) =>
            builder.callMethod(
                "account_sim1qs5mg6tcehg95mugc9d3lpl90clnl787zmhc92cf04wqvqvztr",
                "try_deposit_or_abort",
                [bucket(bucketId)]
            )
    )
    .build();

console.log(manifest.toString());

```

## Constructing Transactions

The `TransactionBuilder` class allows clients to construct transactions in a simple way where the transaction builder takes care of the construction of the various transaction structures needed for a complete transaction. Additionally, this class exposes an interface that allows for easy signing of the transaction through a private key or through any object that implements the `Signer` interface. 

Thee following are examples of the construction of transactions in the cases when the private key is available to load into memory and other cases where the private key might only be available in some hardware device and can not be accessed.
