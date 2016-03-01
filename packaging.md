# RPM
## make spec file
```bash
git clone https://github.com/mimuret/iptables-ext-dns.git
cd iptables-ext-dns
sudo ./install-dependencies.sh
./autogen.sh
./configure --libdir=/lib64
```
## make rpm
```bash
cp iptables-ext-dns.spec ~/rpmbuild/SPECS
curl https://codeload.github.com/mimuret/iptables-ext-dns/tar.gz/v1.1.0 -o  ~/rpmbuild/SOURCES/iptables-ext-dns-1.1.0.zip
rpmbuild -ba ~/rpmbuild/SPECS/iptables-ext-dns.spec
rpm --install ~/rpmbuild/RPMS/x86_64/iptables-ext-dns-1.1.0-0.el6.x86_64.rpm
```
#deb
stub