with the binary compiled just a [minute ago](https://github.com/roninkaizen/testnet/wiki/getting-the-code-and-compile), you might like to 
start the fresh compiled parity-clique-version
with the goerli-testnet to find out what you want to test for yourself.

this is also to be done from the target/release directory

e.g. 
ubuntu@ubu1:~/parity-ethereum-clique/target/release$<BR>
./parity
which would not bring too much- never tried to watch what might happen

with two essential files the testnet becomes reachable and defined:

the goerli.json
available only here:
https://github.com/goerli/testnet/blob/master/parity/goerli.json

and the bootnodes
available only here:
https://github.com/goerli/testnet/blob/master/bootnodes.txt

combined with the "[fresh compiled](https://gist.github.com/roninkaizen/c262b13d34a9088cb82f36229b5c5d51)" binary the command to start it (hopefully) successful is

./parity --base-path /tmp/goerli/parity --chain goerli.json --reserved-peers bootnodes.txt

the command means that you have to downloaded (curl/wget/whatever) both above mentioned files into the /release folder and
check if they are existent and readable for parity "itself"-<BR>
otherwise errors might be thrown, which not belong to parity but but location of the files.
<BR>pressing enter afterwards- it starts
<BR><BR>
within less than 6 hours builded and startable on an outdated standard (64bit) notebook ;-)
<BR><BR><BR><BR>
very nice work guys, thanks a lot for providing the code to test!