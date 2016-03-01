# build & install
##`CentOS 6`
```bash
git clone https://github.com/mimuret/iptables-ext-dns.git
cd iptables-ext-dns
sudo ./install-dependencies.sh

./autogen.sh
./configure --libdir=/lib64
make
sudo make install
```

##`CentOS 7`
```bash
git clone https://github.com/mimuret/iptables-ext-dns.git
cd iptables-ext-dns
sudo ./install-dependencies.sh

./autogen.sh
./configure --libdir=/lib64
make
sudo make install
```
##`ubuntu-14.04.4 `
```
git clone https://github.com/mimuret/iptables-ext-dns.git
cd iptables-ext-dns
sudo ./install-dependencies.sh

./autogen.sh
./configure --libdir=/lib
make
sudo make install
```

# test
```
git clone https://github.com/mimuret/iptables-ext-dns.git
cd iptables-ext-dns
sudo ./install-dependencies.sh --debug
sudo make check
```