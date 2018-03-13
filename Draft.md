# DRAFT

## 1.Installation/Confguration of Witness

## Fork CNX's code base

    git clone https://github.com/cryptonomex/graphene
    mv graphene/ graphene-testnet
    cd graphene-testnet/
    git branch testnet
    git remote set-url origin https://github.com/BitSharesEurope/graphene-testnet
    git push origin testnet

Installation according to :doc:`../installation/Build`

## Configuration

### Blockchain Parameters

The blockchain parameters can be modified in the
[libraries/chain/include/graphene/chain/config.hpp](https://github.com/cryptonomex/graphene/blob/master/libraries/chain/include/graphene/chain/config.hpp) file:

    vim libraries/chain/include/graphene/chain/config.hpp

### Default Seed Node List

We can add a default list of seed nodes that the witness is supposed to
try to connect to in [libraries/app/application.cpp](https://github.com/cryptonomex/graphene/blob/master/libraries/app/application.cpp) and will add the IP/Address and port of the machine we are going to
setup later already:

    testnet.bitshares.eu:11010

The full changeset can be seen in the corresponding [git commit](https://github.com/BitSharesEurope/graphene-testnet/commit/94f0a95be6f80cb5a7926ba6cc920dd795eb3a19)

## Initial Compilation

    cmake .
    make

We first need to compile the graphene toolkit so that we can let it
generate a plain genesis file in the proper format.

-----


## 2. Genesis Configuration

We will create a genesis file named ``my-genesis.json`` that contains
the genesis block:

    mkdir -p genesis
    programs/witness_node/witness_node --create-genesis-json genesis/my-genesis.json
    vim genesis/my-genesis.json

The ``my-genesis.json`` is the initial state of the network.

## Genesis editing


If you want to customize the network's initial state, edit ``my-genesis.json``.
This allows you to control things such as:

- The accounts that exist at genesis, their names and public keys
- Assets and their initial distribution (including core asset)
- The initial values of chain parameters
- The account / signing keys of the ``init`` witnesses (or in fact any account at all).

The chain ID is a hash of the genesis state.  All transaction signatures
are only valid for a single chain ID.  So editing the genesis file will
change your chain ID, and make you unable to sync with all existing
chains (unless one of them has exactly the same genesis file you do).

### Writing final genesis


We now copy our gensis template file over to the graphene root
directory:::

    $ cp genesis/my-genesis.json genesis.json
    $ vim genesis.json
    $ git add genesis.json
    $ git commit -m "Added genesis.json"

The **initial timestamp** needs to be pasted into ``genesis.json`` file
in the initial_timestamp field. Choose it relatively close to the future
where you can generate the genesis block (e.g. now plus 10 minutes).

### Including Genesis into the binaries

To let the binaries know about your new genesis block, we need to
recompile it and provide ``cmake`` with the parameter to identify the
genesis block properly:

    $ make clean
    $ find . -name "CMakeCache.txt" | xargs rm -f
    $ find . -name "CMakeFiles" | xargs rm -Rf
    $ cmake -DGRAPHENE_EGENESIS_JSON="$(pwd)/genesis.json" .

You can add the ``GRAPHENE_EGENESIS_JSON`` to the default parameters by
adding:

    set(GRAPHENE_EGENESIS_JSON "${CMAKE_CURRENT_SOURCE_DIR}/genesis.json" )

to the ``CMakeLists.txt`` file. This way, you don't need to provide this
parameter all the time.

-----


## 3. Initializing Blockchain

## Initializing the genesis block

We initialize the blockchain an generate our first blocks.

The ``--enable-stale-production`` flag tells the ``witness_node`` to
produce on a chain with zero blocks or very old blocks.  We specify the
``--enable-stale-production`` parameter on the command line as we will
not normally need it (although it can also be specified in the config
file).

    programs/witness_node/witness_node --genesis-json genesis.json \
                                      --enable-stale-production \
                                      --data-dir data/testnet

We will already see our chain id:::

    Started witness node on a chain with 0 blocks.
    Chain ID is cf307110d029cb882d126bf0488dc4864772f68d9888d86b458d16e6c36aa74b

.. note:: If other witness produces blocks and witness participation is
          high enough, subsequent runs which connect to an existing
          witness node over the p2p network, or which get blockchain
          state from an existing data directory, need not have the
          ``--enable-stale-production`` flag.

## Setting up block production

Let's create a very basic configuration file in `data/testnet/config.ini`:
    
    $ mkdir -p data/testnet
    $ vim data/testnet/config.ini

All we put into the configuration file is the ids and the keys for the
witnesses so that we can start producing blocks 

    witness-id = "1.6.1"
    witness-id = "1.6.2"
    witness-id = "1.6.3"
    witness-id = "1.6.4"
    witness-id = "1.6.5"
    witness-id = "1.6.6"
    witness-id = "1.6.7"
    witness-id = "1.6.8"
    witness-id = "1.6.9"
    witness-id = "1.6.10"
    # For each witness, add pubkey and private key:
    private-key = ["GPH6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV","5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3"]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]
    private-key = [<pubkey>,<privkey>]

This authorizes the ``witness_node`` to produce blocks on behalf of the
listed ``witness-id``'s, and specifies the private key needed to sign
those blocks.  Normally each witness would be on a different node, but
for the purposes of this testnet, we will start out with all witnesses
signing blocks on a single node.

.. note:: The setting ``rpc-endpoint = 0.0.0.0:11011`` will open up
          the RPC-port `11011` to connect a cli-wallet or web wallet to
          it. With the ``p2p-endpoint = 0.0.0.0:11010`` being accessible
          from the internet, this node can be used as seed node.

Embedding the Genesis block (optional)
**************************************

Now that we have the blockchain established and the used correct genesis
block, we can have it embedded into the binaries directly. For that
reasons we have moved it into the root directory and called it
``genesis.json`` for the default compile toolchain to catch it
automatically. We recompile to include the genesis block with:

    make clean
    find . -name "CMakeCache.txt" | xargs rm -f
    find . -name "CMakeFiles" | xargs rm -Rf
    cmake -DCMAKE_BUILD_TYPE=Release .

Deleting caches will reset all ``cmake`` variables, so if you have used
instructions like :doc:`../installation/Build` which tells you to
set other ``cmake`` variables, you will have to add those variables
to the ``cmake`` line above.

Embedding the genesis copies the entire content of genesis block
into the ``witness_node`` binary, and additionally copies the chain ID
into the ``cli_wallet`` binary.  Embedded genesis allows the following
simplifications to the subsequent instructions:

* You need **not** specify the genesis file on the witness node command
  line, or in the witness node configuration file.
* You need **not** specify the chain ID on the ``cli_wallet`` command line
  when starting a new wallet.

