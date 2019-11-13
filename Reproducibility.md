# Info
This wiki page contains information for reproducing the results in the experiments of the thesis "Alternating Control Flow Graph Reconstruction by Combining Constant Propagation and Strided Intervals with Directed Symbolic Execution". While development may continue on the [master](https://github.com/tpetersonkth/AlternatingControlFlowReconstruction/tree/master) branch, a branch named [thesis](https://github.com/tpetersonkth/AlternatingControlFlowReconstruction/tree/thesis) has been reserved for the version of the software that we used in the thesis branch.

For each of the experiments in the [results folder](https://github.com/tpetersonkth/AlternatingControlFlowReconstruction/tree/thesis/results), there is an info.txt file. This file contains information whether the experiment was executed with or without the --dse-only-once flag which is used to execute the first version of the ACFR algorithm. Furthermore, the file also contains a commit hash which corresponds to the commit at which the experiments were executed. For more specific information about the execution, it is possible to read the output.txt file which contains all the output of Jakstab during all the executions of each binary. Note that it contains one summary per minute for analyses which took more than one minute. 

# Environment
## OS / Environment

Distributor ID: Ubuntu  
Description: Ubuntu 18.04.3 LTS  
Release: 18.04  
Codename: bionic  
Python version: 3.6.8  
Manticore version: 0.3.0  
Java version: 11.0.4

## Python Packages:
ailment==8.19.7.25  
alabaster==0.7.12  
ana==0.6  
angr==8.19.7.25 -e git+https://github.com/axt/angr-utils@7fd826a16b511727148f727150cea1d7ba6985f5#egg=angr_utils  
apturl==0.5.2  
archinfo==8.19.7.25  
asn1crypto==0.24.0  
Babel==2.7.0  
bingraphvis==0.3.0  
bitstring==3.1.6  
Brlapi==0.6.6  
cachetools==3.1.1  
capstone==4.0.1  
certifi==2019.9.11  
cffi==1.12.3  
chardet==3.0.4  
claripy==8.19.7.25  
cle==8.19.7.25  
command-not-found==0.3  
cooldict==1.4  
coverage==4.5.4  
cryptography==2.1.4  
crytic-compile==0.1.3  
cupshelpers==1.0  
cytoolz==0.10.0  
decorator==4.4.0  
defer==1.0.6  
distro-info===0.18ubuntu0.18.04.1  
docutils==0.15.2  
dpkt==1.9.2  
eth-hash==0.2.0  
eth-typing==2.1.0  
eth-utils==1.7.0  
future==0.18.0  
gitdb2==2.0.6  
GitPython==3.0.3  
httplib2==0.9.2  
idna==2.8  
imagesize==1.1.0  
itanium-demangler==1.0  
Jinja2==2.10.1  
keyring==10.6.0  
keyrings.alt==3.0  
keystone-engine==0.9.1.post3  
language-selector==0.1  
launchpadlib==1.10.6  
lazr.restfulclient==0.13.5  
lazr.uri==1.0.3  
louis==3.5.0  
macaroonbakery==1.1.3  
Mako==1.0.7 -e git+https://github.com/trailofbits/manticore.git@c2b46f16572800cbbdc82943f3e59992d71515ae#egg=manticore  
MarkupSafe==1.1.1  
mulpyplexer==0.8  
netifaces==0.10.4  
networkx==2.3  
nose==1.3.7  
oauth==1.0.1  
olefile==0.45.1  
packaging==19.2  
pbr==5.4.3  
pefile==2019.4.18  
pexpect==4.2.1  
Pillow==5.1.0  
plumbum==1.6.7  
ply==3.11  
prettytable==0.7.2  
progressbar==2.5  
protobuf==3.10.0  
psutil==5.6.3  
pycairo==1.16.2  
pycparser==2.19  
pycrypto==2.6.1  
pycups==1.9.73  
pydot==1.4.1  
pyelftools==0.25  
pyevmasm==0.2.0  
Pygments==2.4.2  
pygobject==3.26.1  
pymacaroons==0.13.0  
PyNaCl==1.1.2  
pyparsing==2.4.3  
pyRFC3339==1.0  
pysha3==1.0.2  
PySMT==0.8.0  
python-apt==1.6.4  
python-dateutil==2.6.1  
python-debian==0.1.32  
pytz==2019.2  
pyvex==8.19.7.25  
pyxdg==0.25  
PyYAML==5.1.2  
reportlab==3.4.0  
requests==2.22.0  
requests-unixsocket==0.1.5  
rlp==1.1.0  
rpyc==4.1.2  
SecretStorage==2.3.1  
simplejson==3.13.2  
six==1.12.0  
smmap2==2.0.5  
snowballstemmer==1.9.1  
sortedcontainers==2.1.0  
Sphinx==2.2.0  
sphinxcontrib-applehelp==1.0.1  
sphinxcontrib-devhelp==1.0.1  
sphinxcontrib-htmlhelp==1.0.2  
sphinxcontrib-jsmath==1.0.1  
sphinxcontrib-qthelp==1.0.2  
sphinxcontrib-serializinghtml==1.1.3  
ssh-import-id==5.7  
stevedore==1.31.0  
system-service==0.3  
systemd-python==234  
toolz==0.10.0  
ubuntu-drivers-common==0.0.0  
ufw==0.36  
unattended-upgrades==0.1  
unicorn==1.0.1  
urllib3==1.25.6  
usb-creator==0.3.3  
virtualenv==15.1.0  
virtualenv-clone==0.5.3  
virtualenvwrapper==4.8.4  
wadllib==1.3.2  
wrapt==1.11.2  
xkit==0.0.0  
z3-solver==4.8.6.0  
zope.interface==4.3.2  