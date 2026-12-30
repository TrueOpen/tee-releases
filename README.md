# TrueOpen TEE gateway releases

A TEE gateway is a TrueOpen gateway that runs in a hardware-protected virtual machine (AMD SEV-SNP on Google Cloud), from a
system image that nobody can log in to. This repository publishes the signed list of images such a gateway may run, so that
anyone can check a gateway from outside.

| Network | List | Signing key |
|---|---|---|
| `trueopen-testnet-1` | none was published | [`testnet/KEY.md`](testnet/KEY.md), **testnet only** |
| `trueopen-testnet-2` | `testnet/releases.json`, not published yet | [`testnet/KEY.md`](testnet/KEY.md), **testnet only** |

A list counts only with a valid signature. Until the signed testnet list is here, the commands below have nothing to check.
There is no mainnet, and no mainnet key, yet. Never accept the testnet key for a network not named in this table.

## Check a gateway

1. Build the verifier on your own machine from the [gateway](https://github.com/TrueOpen/gateway) source (Go required):

       git clone https://github.com/TrueOpen/gateway && cd gateway
       CGO_ENABLED=0 go build -trimpath -o nexus-tee-verify ./cmd/nexus-tee-verify

2. Run it. Take the gateway's address from the chain, and the key from `testnet/KEY.md`:

       ./nexus-tee-verify \
         --builder-address <gateway address, trueopen1...> \
         --chain-id trueopen-testnet-2 --chain-grpc https://testnet-grpc.trueopen.ai:443 \
         --release-list https://raw.githubusercontent.com/TrueOpen/tee-releases/main/testnet/releases.json \
         --release-key 68609a7b68e9f19c3c9f5aaa941974526437ea18acd33b061a54ac764ab2aa38 \
         --firmware-endorsement auto --crl-file auto

Exit code 0 means every check passed. Not every gateway is a TEE gateway; for one that is not, the check fails.
Use a chain node you run yourself if you can: the node names the gateway's address and keys.

## Rebuild an image

The signers decide what is on the list, so do not take their word for it. Each entry names a commit and a network directory of
the gateway repository. Follow [`deploy/tee-image`](https://github.com/TrueOpen/gateway/tree/main/deploy/tee-image) at that
commit and compare your `image.json` with the `manifest` of the entry. They must be identical.

## What a passed check means

It means that the gateway holding the keys registered on the chain runs exactly a listed image, on a genuine AMD processor with
the firmware the list requires.

It does not mean:

- **That your content is confidential.** The GPU node that runs an order and the nodes selected to verify it read its content,
  and, for now, not every gateway that handles an order is a TEE gateway.
- That Google need not be trusted. The AMD report covers the virtual firmware; the measurement of the system and the program comes
  from Google's virtual TPM.
- That the gateway is available, or that its program has no defects.

## Updates and revocation

Each list has a higher `sequence` than the one before and an expiry date. An image is revoked by an entry with `revoked` set, or by
leaving it out. Fetch the list again regularly; after its expiry the verifier refuses it.
