# How to set up and configure a full Ergo node

This tutorial explains how to install and configure an Ergo node.

## Node security

There are a few important aspects of node usage that your wallet and money's safety depends on:
* An Ergo node requires storing security-critical parameters in the configuration file. You should never make this file public.
* An Ergo node provides a REST API for interacting with the built-in wallet. Sensitive API methods require a security token, which should never be sent over untrusted channels.


To run an Ergo node you need JRE version >= 8 to be installed. One way to install it is to use [Oracle implementation of Java](https://www.oracle.com/technetwork/java/javase/downloads/index.html).

When the environment is ready it is time to download the latest [Ergo client release](https://github.com/ergoplatform/ergo/releases/) and create a configuration file.
Note that instead of downloading the jar, you can clone the repository and create the jar yourself using [SBT](https://www.scala-sbt.org/) by issuing the `sbt assembly` command.

## Start node for the first time

All configuration parameters are passed through a config file. In your configuration file, you only need to rewrite parameters that you want to change from the default values. Below is an example of a config file, which already contains default values.

	ergo {
	  directory = ${ergo.directory}"/.ergo"
	  node {
	    mining = false
	  }
	  wallet.secretStorage.secretDir = ${ergo.directory}"/wallet/keystore"
	}

The parameter `${ergo.directory}` points to the directory where the jar is run from.

Save the above snippet in a file `ergo.conf` and run the node for the first time using the command:

     java -jar ergo-<release>.jar --mainnet -c ergo.conf

After the node starts up, following the below steps.

## Compute the hash of your secret

Go to http://127.0.0.1:9053/swagger#/utils/hashBlake2b and compute hash of your secret. See the image below
![Compute Hash of secret](https://user-images.githubusercontent.com/23208922/69916676-ed233400-1483-11ea-8582-f61c38478d31.png)

In our example, the secret is `hello` whose hash corresponds to `324dcf027dd4a30a932c441f365a25e86b173defa4b8e58948253471b81b72cf`. 

**IMPORTANT** You must set a different and strong secret. 

![response](https://user-images.githubusercontent.com/23208922/69916509-c3690d80-1481-11ea-869f-630cd59cc525.png)

## Update config file with API key hash

Edit the config file to contain the above hash. The file should look as follows:

	ergo {
	  directory = ${ergo.directory}"/.ergo"
	  node {
	    mining = false
	  }
	  wallet.secretStorage.secretDir = ${ergo.directory}"/wallet/keystore"
	}
	
	scorex {
	 restApi {
	    # Hex-encoded Blake2b256 hash of an API key. Should be 64-chars long Base16 string.
	    # below is the hash of the string 'hello'
	    # replace with your actual hash 
	    apiKeyHash = "324dcf027dd4a30a932c441f365a25e86b173defa4b8e58948253471b81b72cf"
	  }
	}

## Initialize wallet

Restart the node and go to [http://127.0.0.1:9053/panel](http://127.0.0.1:9053/panel) to access the panel. First set the API key secret from the previous step. Note that you need to set the **secret** and not the hash from the config file. Finally, click on initialize wallet. See images below:

![set API key](https://user-images.githubusercontent.com/23208922/69916579-b7ca1680-1482-11ea-880e-251c8139a613.png)
![click on initialize wallet](https://user-images.githubusercontent.com/23208922/69916584-d4fee500-1482-11ea-838c-e8aba9f41c76.png)

You must enter a wallet password. The mnemonic password is optional. After you click submit, the wallet will return a mnemonic sentence as shown below. 
![mnemonic sentence](https://user-images.githubusercontent.com/23208922/69916693-2360b380-1484-11ea-9366-1bf9eb0f8b30.png)

You must copy this sentence and save it in a safe place. This sentence will be needed to restore the wallet on a different computer.

## Get Wallet Addresses

This is the final step to ensure you have set up the node properly. It will return the current addresses in the wallet. 

First, go to the swagger UI at [http://127.0.0.1:9053/swagger](http://127.0.0.1:9053/swagger) and set your API key (the secret from earlier) at the top of the page (see below figure)
![Enter API key](https://user-images.githubusercontent.com/23208922/69916784-450e6a80-1485-11ea-9bb5-681438d11970.png)

After the password is entered and you have clicked "Authorize", you will be shown the popup below:
![Logged in](https://user-images.githubusercontent.com/23208922/69916787-4a6bb500-1485-11ea-90c8-39b274d0f36d.png)

Now navigate to [http://127.0.0.1:9053/swagger#/wallet/walletAddresses](http://127.0.0.1:9053/swagger#/wallet/walletAddresses) and click on "Try it out". You will be shown the list of addresses in your wallet.

![Get addresses](https://user-images.githubusercontent.com/23208922/69916855-f9a88c00-1485-11ea-8705-887ccffe6471.png)

You can now explore the REST API at [http://127.0.0.1:9053/swagger](http://127.0.0.1:9053/swagger) to see the available methods. 